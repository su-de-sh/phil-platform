---
type: "plan"
ticket: "FFE-2976"
title: "FFE-2976 Plan"
created: "2026-02-27"
tags: ["#plan", "#phil"]
---

# FFE-2976: PDF-to-TIFF Conversion Research

> Parent ticket: [[FFE-2976]]

## Fax TIFF Standard Requirements (RFC 3949)

Before evaluating approaches, the target output format:

| Parameter | Requirement |
|-----------|------------|
| Color depth | 1-bit monochrome (bilevel) |
| Compression | CCITT Group 4 (T.6/MMR) preferred; Group 3 (T.4/MH/MR) also accepted |
| Resolution | 204×196 DPI (fine mode) or 204×98 DPI (standard mode) |
| Page width | 1728 pixels (Letter/A4), 2048 (B4), or 2432 (A3) |
| Format | Multi-page TIFF (one TIFF file, multiple pages) |

Group 4 is preferred over Group 3 — better compression, widely supported by modern fax systems.

---

## Candidate Approaches

### Option 1: Ghostscript Sidecar Container (Recommended)

**How it works:** Run Ghostscript as a lightweight sidecar Docker container (like we do with Gotenberg). CAPI calls it over HTTP to convert PDF bytes → TIFF bytes.

**Command equivalent:**
```bash
gs -q -sDEVICE=tiffg4 -r204x196 -dBATCH -dPDFFitPage -dNOPAUSE -sOutputFile=out.tif in.pdf
```

**Implementation:**
- Use or build a thin HTTP wrapper around Ghostscript (similar to Gotenberg's API pattern)
- Accept PDF via multipart POST, return TIFF bytes
- Container: `minidocks/ghostscript` (~30MB) or custom Alpine + `apk add ghostscript`
- Add to `run_container.sh` and EKS deployment alongside Gotenberg

**Pros:**
- Ghostscript is the gold standard for PDF rasterization — battle-tested, handles edge cases
- Direct fax-format TIFF output (`tiffg4` device) — no intermediate steps
- Tiny container footprint (~30-50MB Alpine-based)
- No changes to CAPI Docker image — keeps it lean
- Same sidecar pattern as Gotenberg (team already understands this)
- Full control over resolution, compression, page size

**Cons:**
- Another container to deploy and maintain
- Need to build or find a thin HTTP wrapper (Gotenberg doesn't wrap GS for TIFF)
- Ghostscript has had CVEs historically — need to pin versions and update regularly

**Docker compatibility:** Excellent. Already proven pattern with Gotenberg.

---

### Option 2: Ghostscript Installed in CAPI Image

**How it works:** Add `ghostscript` package to the CAPI Dockerfile. Call `gs` via `os/exec` from Go code.

**Implementation:**
```dockerfile
FROM golang:1.23
RUN apt-get update && apt-get install -y ghostscript && rm -rf /var/lib/apt/lists/*
```
```go
cmd := exec.CommandContext(ctx, "gs", "-q", "-sDEVICE=tiffg4", "-r204x196",
    "-dBATCH", "-dPDFFitPage", "-dNOPAUSE", "-sOutputFile="+outPath, inPath)
```

**Pros:**
- No extra container — simpler deployment topology
- Direct process execution — no network overhead
- Same Ghostscript quality as Option 1

**Cons:**
- Bloats CAPI image (~80-120MB for Ghostscript + deps)
- Mixes concerns — CAPI image currently has no system-level image processing deps
- `os/exec` with temp files introduces cleanup/security considerations
- Harder to scale independently (can't scale PDF conversion separately from CAPI)
- Ghostscript CVEs now affect the main application container

**Docker compatibility:** Works, but increases image size and attack surface.

---

### Option 3: libvips Sidecar (or in-process via CGo)

**How it works:** Use libvips (fast, low-memory image library) to load PDF pages and save as TIFF.

**Implementation:**
- libvips can load PDFs via poppler or PDFium backend
- Save as TIFF with `tiffsave` supporting CCITT compression
- Go binding: `github.com/davidbyttow/govips/v2`

**Pros:**
- Very fast — 4x faster than ImageMagick, low memory footprint
- Supports TIFF with various compression options
- Go bindings available (govips)

**Cons:**
- PDF support requires poppler or PDFium — adds significant dependencies
- CGo dependency if used in-process (complicates cross-compilation, CI)
- CCITT Group 4 fax-format TIFF output is less straightforward than Ghostscript's native `tiffg4` device
- Less battle-tested for fax-specific TIFF than Ghostscript
- Would need to handle monochrome conversion + dithering manually

**Docker compatibility:** Works in container. Heavier dependency chain than Ghostscript alone.

---

### Option 4: Cloud/SaaS API (ConvertAPI, Aspose, etc.)

**How it works:** Send PDF to a third-party cloud API, receive TIFF back.

**Pros:**
- Zero infrastructure to maintain
- No Docker changes
- Handles edge cases and format compliance

**Cons:**
- External dependency for a critical path (prescription transfer)
- Latency — network round-trip to external service
- Cost per conversion (volume-based pricing)
- PHI/HIPAA concerns — sending prescription fax content to third-party service
- Vendor lock-in

**Docker compatibility:** N/A — no container changes needed.

---

### Option 5: AWS Lambda with Ghostscript Layer

**How it works:** Deploy a lightweight Lambda function with the pre-built [Ghostscript Lambda layer](https://github.com/shelfio/ghostscript-lambda-layer). CAPI invokes it synchronously via the existing `plib/pcore/aws/lambda/lambda_service.go` SDK wrapper — send PDF bytes in, get TIFF bytes back.

**Pre-built layer ARN:** `arn:aws:lambda:<REGION>:764866452798:layer:ghostscript:<VERSION>`
Ghostscript binary available at `/opt/bin/gs` inside the Lambda.

**Implementation:**
```python
# Lambda handler (Python 3.12, matching script-store pattern)
import subprocess, base64, json, tempfile, os

def handler(event, context):
    pdf_bytes = base64.b64decode(event["pdf_base64"])
    with tempfile.NamedTemporaryFile(suffix=".pdf", delete=False) as f_in:
        f_in.write(pdf_bytes)
        in_path = f_in.name
    out_path = in_path.replace(".pdf", ".tif")
    subprocess.run([
        "/opt/bin/gs", "-q", "-sDEVICE=tiffg4", "-r204x196",
        "-dBATCH", "-dPDFFitPage", "-dNOPAUSE",
        "-sOutputFile=" + out_path, in_path
    ], check=True)
    with open(out_path, "rb") as f_out:
        tiff_b64 = base64.b64encode(f_out.read()).decode()
    os.unlink(in_path)
    os.unlink(out_path)
    return {"tiff_base64": tiff_b64}
```

**CAPI invocation (Go):**
```go
lambdaSvc, err := lambdautil.ConnectLambda(ctx, &lambdautil.Config{
    FunctionName: pconfig.GetString("aws.pdfToTiff.lambda.functionName"),
    Region:       pconfig.GetString("aws.region"),
})
resp, err := lambdaSvc.Invoke(ctx, map[string]string{"pdf_base64": base64PDF})
```

**Pros:**
- Zero container overhead — no sidecar to deploy, no CAPI image changes
- Serverless scaling — handles spikes without capacity planning
- CAPI already has Lambda invocation pattern (`plib/pcore/aws/lambda/lambda_service.go`)
- `script-store/` provides a proven Terraform deployment template (Python 3.12, X-Ray, IAM)
- Pre-built Ghostscript layer exists — no need to compile GS ourselves
- Same Ghostscript `tiffg4` quality as Options 1 & 2
- HIPAA safe — stays within AWS VPC
- Pay-per-invocation — zero cost when idle (Sterling transfers are low-volume)
- Easy to version/update independently of CAPI deploys

**Cons:**
- Lambda payload limit: 6MB synchronous (request + response) — large multi-page faxes could exceed this
  - Mitigation: use S3 as intermediary (upload PDF to S3, Lambda reads/writes S3, return S3 URI)
- Cold start latency (~1-3s for Python + GS layer) on first invocation
  - Mitigation: provisioned concurrency if latency matters, or accept it since transfers aren't real-time
- Lambda timeout default 15min max — should be fine for single-fax conversion
- Another Lambda to maintain in `script-store/` infra

**Docker compatibility:** N/A — no container changes. Deployed via Terraform like existing Lambdas.

---

## Comparison Matrix

| Criteria | GS Sidecar | GS in CAPI | libvips | Cloud API | Lambda + GS Layer |
|----------|-----------|------------|---------|-----------|-------------------|
| Fax TIFF quality | Excellent | Excellent | Good | Good | Excellent |
| Docker image impact | None (separate) | +80-120MB | +100MB+ | None | None |
| Deployment complexity | Medium | Low | Medium | Low | Low (Terraform) |
| Operational overhead | Medium | Low | Medium | Low | Very Low |
| Scalability | Independent | Tied to CAPI | Tied to CAPI | Unlimited | Auto-scales |
| HIPAA/PHI safety | In-cluster | In-cluster | In-cluster | Risky | In-VPC |
| Team familiarity | High (Gotenberg) | High | Low | Medium | High (script-store) |
| Maintenance burden | Pin GS + HTTP wrapper | Pin GS version | Pin vips+poppler | Vendor manages | Pin GS layer version |
| Cost model | Always-on container | Part of CAPI | Part of CAPI | Per-conversion | Pay-per-invoke |
| Payload size limit | Unlimited | Unlimited | Unlimited | Varies | 6MB sync (S3 workaround) |

---

## Recommendation: Option 5 — AWS Lambda with Ghostscript Layer

**Justification:**
1. **Lowest operational overhead** — no new containers to deploy, monitor, or scale; AWS manages the runtime
2. **Existing patterns** — CAPI already invokes Lambdas via `plib/pcore/aws/lambda/lambda_service.go`; `script-store/` has Terraform templates for Python 3.12 Lambdas
3. **Same Ghostscript quality** — uses `tiffg4` device for spec-compliant fax TIFFs, identical to the sidecar approach
4. **Zero idle cost** — Sterling transfers are relatively low-volume; pay-per-invocation is ideal
5. **HIPAA safe** — stays within AWS VPC, no PHI leaves the network
6. **No CAPI image changes** — keeps the Docker image lean
7. **Independent versioning** — update GS layer or Lambda code without redeploying CAPI

**The 6MB payload limit** is the main trade-off. For most single-prescription faxes this is fine. If multi-page faxes exceed this, use S3 as an intermediary (PDF in → S3 URI → Lambda → TIFF to S3 → CAPI reads).

**Runner-up: Option 1 (GS Sidecar)** — better if we need unlimited payload size or sub-100ms latency. Worth revisiting if Lambda cold starts or payload limits become issues in practice.

**Implementation path:**
1. Create Lambda function in `script-store/functions/pdf_to_tiff/` (Python 3.12)
2. Add Ghostscript layer (`shelfio/ghostscript-lambda-layer`)
3. Add Terraform module in `script-store/infrastructure/modules/`
4. Add pconfig key `aws.pdfToTiff.lambda.functionName`
5. Add `plib/pcore/pdf/pdf_to_tiff.go` invoking Lambda via existing SDK wrapper
6. Wire into Sterling `buildOrderRequest` with base64-encoded TIFF attachment

---

## Open Questions
See [[FFE-2976-questions]]
