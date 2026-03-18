

# Task Queing


## OPS Dash
Send PP button ->

## cs_dash_rx_controller.go

 handlePhilRxTransferToPartnerPharmacy -> if IsStandardAPIEnabled -> QueueTransferRequest 



## partner_api.go

QueueTransferRequest -> standard.QueueStandardAPIRequest

## Standard.go
QueueStandardAPIRequest -> Save requestDataInAPI log -> common.InitateAPIStatus -> Task Queued of Task type Prescription_Transfer_Request 
Note:- all the info(attributes) of the task is saved while pushing the task in queue 


TO Figure OUt (How the go routine cosumes this task)

# Task Execution

## Standard-task.json 
Task type **(Prescription_Transfer_Request)** is linked with the action **(standard.pp_api_action.requestPrescriptionTransfer)** in **standard-task.json** 

## direct_transfer_action.go
the action **(standard.pp_api_action.requestPrescriptionTransfer)** is mapped with **SendPrescriptionTransferToPartner** 


SendPrescriptionTransferToPartner -> Get Req log by Request ID -> Get API Config -> TriggerTransferRequestAction -> TriggerTransferResponseAction

Here TriggerTransferRequestAction somehow calls sterling.transfer.prescriptionAction 
which is an action defined in  **sterling_action.go** file


## Sterling_action.go


sterling.transfer.prescriptionAction -> sendSterlingPrescriptionTransferAction -> Get logs from StandardAPIPPLogs -> Get Pconfig -> common.GetTransferRequestFromLogs(logs) ->
**sendPrescriptionTransferRequest** (sterling_direct_transfer.go) -> Response, err -> if error transform response -> if no error SaveTransfromedLogs for response - return the transformed Response

