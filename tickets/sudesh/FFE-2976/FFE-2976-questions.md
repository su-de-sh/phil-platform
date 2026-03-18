---
type: "questions"
ticket: "FFE-2976"
title: "FFE-2976 Questions"
created: "2026-02-27"
tags: ["#questions", "#phil"]
---

# FFE-2976: Questions

> Parent ticket: [[FFE-2976]]

## Open
- [ ] What TIFF format does Sterling's Attachments array actually expect? (base64-encoded TIFF? specific compression? resolution?) — check Sterling API docs or ask Sterling contact
- [ ] Does Sterling accept multi-page TIFF or one attachment per page? — affects how we handle multi-page faxes
- [ ] Do we have an existing thin HTTP wrapper pattern we can reuse for the Ghostscript sidecar, or should we build from scratch?
- [ ] What are the EKS resource limits for sidecar containers? (memory/CPU for Ghostscript)
- [ ] Should the sidecar live in the same pod as CAPI (true sidecar) or as a separate service (like Gotenberg)?

## Answered
(none yet)
