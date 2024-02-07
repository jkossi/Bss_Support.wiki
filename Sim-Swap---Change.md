## When is a Sim Change Successful

A Sim change is in a successful state if all the following are through:

1. The current sim number in the last successful Sim Change request in DCLM matches with the IMSI in the technical services tab.
2. The current sim number in the last successful Sim Change request in DCLM matches with the `simNumber` and `imsiNumber` in the `Product` collection of `dclm_prod_bss` database.
3. The current sim number in the active product offering in DCLM matches with the simNumber in DB.

## Unauthorized Sim Swap Error

![Sample Error](https://prod-files-secure.s3.us-west-2.amazonaws.com/b74163e6-9620-4f06-a6cc-edce9021aad4/7a8d20fa-1708-4cee-a18b-1d016833d34b/Untitled.png)

Sample Error

1. Please check if the current sim number in the failed **SIM Change request** matches with IMSI in technical services and the offering tab?
2. If It does not match, take the current sim number used for the sim change request and check if the sim number is spared?
    1. if sim number is not spared, spare the sim number and ask requester to retry
3. If Step 1 is successful, somehow the sim change completed on the network, so we would need to follow the steps in this section: **3004**

### Resubmit Failed Sim Swap Request

```bash
# Host
10.135.53.134

# username
root

# password
root@1234

cd dm/michael

cd REQUEST_RESUBMISSION

python3 resubmitRequest.py [pi here]
```

### Wrong SIM Swap Resolution

1. Please spare the old SIM number, following the steps in [[Bulk Spare Serial](https://www.notion.so/Bulk-Spare-Serial-777e064aaadb447dbca9c493f56869e1?pvs=21)](https://www.notion.so/Bulk-Spare-Serial-777e064aaadb447dbca9c493f56869e1?pvs=21) and initiate the SIM swap once again with old serial.

**Sample email to send to the requester after sparing old sim serial**

```
The old sim serial has been spared, please kindly initiate the sim Swap once again on the affected number with the old serial number.
```

### Partial SIM Status Resolution

![Sample SIM SWAP in partial status](https://prod-files-secure.s3.us-west-2.amazonaws.com/b74163e6-9620-4f06-a6cc-edce9021aad4/81c86ea7-4e47-4a44-bf6a-b30a46d53d43/Untitled.png)

Sample SIM SWAP in partial status

1. Take the PO from the requests i.e PO27464497 and search in `ve_transaction_logs`
2. If record is found, expand the response to see the error code
3. Get the last three digit of the response error code and search in this document for resolution steps.

### User number has expired, kindly ask them to recharge

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/b74163e6-9620-4f06-a6cc-edce9021aad4/df0f1968-1dae-4ec0-9c13-6bb326703707/Untitled.png)

1. Check the number in DCLM
2. Click on Requests in the top navigation
3. On the requests page, if the page is blank as shown below, per George, respond with: Please user’s number has expired, kindly ask them to recharge.

### Unable to enter serial

Please also note that you can use the **"SIMSWAP:Unable To Enter Serial"** quick link in DCLM to resolve this issue next time.

### Error Code 302

Send an email mentioning @**[BSSDigitalOperations.GH@mtn.com](mailto:BSSDigitalOperations.GH@mtn.com)**

**Sample Email To Send**

Please don’t copy and paste the @**[BSSDigitalOperations.GH@mtn.com](mailto:BSSDigitalOperations.GH@mtn.com)** part, start typing it in the email body and it will show up

```
@**BSSDigitalOperations.GH@mtn.com Please kindly assist with this issue.**
```

### Error Code ending in 323, 1002, 301

Send an email mentioning @**[BSSDigitalOperations.GH@mtn.com](mailto:BSSDigitalOperations.GH@mtn.com)**

**Sample Email To Send**

Please don’t copy and paste the @**[BSSDigitalOperations.GH@mtn.com](mailto:BSSDigitalOperations.GH@mtn.com)** part, start typing it in the email body and it will show up

```
@**BSSDigitalOperations.GH@mtn.com Please kindly assist with this issue.**
```

### Error Code ending in 019, 027, 014

1. Search for the phone number in DCLM  e.g. 547558472
2. Check the technical details tab in DCLM, if HLR details of the number are displayed?
3. ~~If details are displayed as shown in the screenshot below, kindly ask the requester to try again~~ ***New changes:*** If details are displayed as shown below, please send to Michael’s team as mentioned in step 4

![Number with HLR Details](https://prod-files-secure.s3.us-west-2.amazonaws.com/b74163e6-9620-4f06-a6cc-edce9021aad4/b28200d1-3ca6-4def-bcfb-12423fdf4735/HLR_Details.png)

Number with HLR Details

1. If there are no HLR details as shown in the screenshot below, send to Michael’s team just mention @**[BSSDigitalOperations.GH@mtn.com](mailto:BSSDigitalOperations.GH@mtn.com)** in the email.

### 2002, 1002

1. Please check if the current sim number in the failed **SIM Change request** matches with IMSI in technical services and the offering tab?
2. If step 1 is successful, 
    1. Take the PO of the failed request and check the status in `ve_transaction_logs` before proceeding
    2. If status is `Success`, then proceed with completing the request in KAFKA as we do for 403 SIM Swap errors
    3. if status is `Failure`, don’t complete the request in Kafka.
3.  If step (1) is not successful, send an email mentioning @**[BSSDigitalOperations.GH@mtn.com](mailto:BSSDigitalOperations.GH@mtn.com)** 

**Sample Email To Send**

Please don’t copy and paste the @**[BSSDigitalOperations.GH@mtn.com](mailto:BSSDigitalOperations.GH@mtn.com)** part, start typing it in the email body and it will show up, then click to select it

```
@**BSSDigitalOperations.GH@mtn.com Please kindly assist with this issue.**
```

### 3004

1. Check if sim swap is successful, i.e. the current sim number in the sim request must be equal to IMSI in technical services. 
2. if Step (1) is not successful, per Daniel tell them to try with a new serial (i.e. The new sim number is active on the network)
3. if step (1) is successful, sim change was somehow completed. Follow the steps in **403 section**

### Sample email message

```
Hi sklss,

Kindly note that the request has now been processed successfully.
```

### 3003

Update Sim technology from LTE to VoLTE and vice versa

1. Search for the number in DCLM
1. Navigate to the Offering tab, to see the current active sim number
2. Search for the number in the `Product` collection, with the `publicIdentifier`
3. Expand the `productRelationship` key, and pick the ID’s of the Products. Make sure these products are active
4. Update the Sim technology of the Products in step (4) that matches the Sim number in Step 
5. We should also update the JSON record of the root product, in the product relationships key; remove any other child products that do not match the current product offer or sim details in technical service

![SIm Details Section of Offering Tab](https://prod-files-secure.s3.us-west-2.amazonaws.com/b74163e6-9620-4f06-a6cc-edce9021aad4/41e2db4b-26ae-4e19-9d1f-22f8ed2aab29/Sim_Details_in_Technical_Services.png)

SIm Details Section of Offering Tab

1. Under the Change of Sim Technology section, after changing to VoLTE and everything works this should change to LTE, see screenshot below:

![After Changing to VoLTE.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/b74163e6-9620-4f06-a6cc-edce9021aad4/de78b0c0-f1aa-4c2b-8008-902c946f2d43/After_Changing_to_VoLTE.png)

### 13005 (Working)

Is the new sim and old sim shown on the sim swap request?

If Both are showing, send to Michael

If only one is Showing, ask them to retry

### Error code 534

1. Check if the old sim number, matches with the imsi in technical services and offering tab
2. if Step 1 is successful, Check PO in `ve_transaction_logs` of the last Sim change request in DCLM, to see if the status is successful or not
3. if the status is not successful, Check if the current sim number in the request is spared, you can use the serial release script
4. Resubmit the request, using the step in resubmit request section (just search for resubmit with ctrl + f) on this page
5. After resubmitting if you get a 400 error, complete the request in KAFKA as we do in a 400 error

### Error while executing flow

```sql
**error while executing flow, error details: error while executing flow: ProvisioningSR , HTCL-02007 Unable to execute HTTP request**
```

1. For this one wait for a while, it might be complete after some time
2. Check if sim swap went through by looking if the current sim number of the new sim change request matches  with IMSI in technical services in the DCLM web portal
3. If it does not match, ask them to retry again

### SIM Swap Error Code ending in 351000323

1. Check if the current sim details in the request are the same as IMSI in technical services, 
2. Check if HLR details are present or not, if there are no HLR details send to Michael’s team
3. If there are HLR details, Take the current sim number in the request and spare using the script

### The swap was Completed Successfully but Sim has the status “created”

Update Sim status from created to active. Go to product relationship take the last one (2) take the ID and find it by _id, check the status of the SIM if it is created change it to active.

### When Sim Change Request is in Draft mode

Treat as cannot enter serial, so you update the current sim number and imsi in mongo DB

### Error 504 Nginx Gateway Timeout

See Sample Error Below:

```sql
error while executing flow, error details: error while executing flow: DRM , response error with status code 504: <html> <head><title>504 Gateway Time-out</title></head> <body> <center><h1>504 Gateway Time-out</h1></center> <hr><center>nginx</center> </body> </html
```

1. Check the last sim change request in DCLM and assert that the new sim number matches with the IMSI in technical services.
2. If Step (1) is successful, per Michael it means that the sim change process was successfully completed on the network, so all we need do is to follow steps 4  - 5 in the section below: **400, 402, 403 Forbidden Sim Swap Error Resolution**

## 400, 402, 403 Forbidden Sim Swap Error Resolution

```sql
ErrorCode : 400
Message : Product Order fulfilment failed in ESF
Reason : { "CommonInformation" : { "ResponseDateTime" : "2023-11-22T11:35:15.793", "TransactionID" : "2023112211350960325", "MSISDN" : "233596790889", "Sender" : { "ID" : "EDA" } }, "Response" : { "Code" : "341000019", "Description" : "Failure" }}{ { "CommonInformation" : { "ResponseDateTime" : "2023-11-22T11:35:15.793", "TransactionID" : "2023112211350960325", "MSISDN" : "233596790889", "Sender" : { "ID" : "EDA" } }, "Response" : { "Code" : "341000019", "Description" : "Failure" }} }
Date : 22 Nov 2023 11:35
```

```sql
{"name":"Forbidden","message":"User does not have the necessary permissions.","code":403,"className":"forbidden","errors":{}}
```

1. For 403, find the number in DCLM web portal
2. Check that the current sim number showing in the failed SIM change request matches with the IMSI number in the technical services tab
3. If it matches, it means that the Sim Swap was provisioned successfully on the network
4. Take the PO number from the failed requests in DCLM and check in `ve_transaction_logs`

 of  `dclm_prod_bss` database.

1. Check the PO in `ve_transaction_logs`, and follow the steps below: 
    1. If `statusCode` is `400` / `status` is `Failure`, we stop the operation
    2. if `statusCode` is `200` / `status` is `Success`, we proceed with the Kafka message push below to complete the request:
        
        ```bash
        # Open Putty and connect o
        # Host: 
        10.135.53.134
        
        # Username: 
        root
        
        # Password: 
        root@1234
        
        cd dm/michael
        cd KAFKA_CMD/
        
        # Replace PI53324795 with the request ID in DCLM
        python3 getKafkaCommand.py PI53324795
        
        # Copy the echo text command genereated by script in the shell
        # The comam
        echo '{"correlationId":"29273397599126096","serviceName":"ProductOrder","fieldPath":"Patch","eventId":"644ebb7d-ba3e-4f33-a6e4-ec740cbdce6a","eventTime":"2023-12-15 14:24:25.201Z","eventType":"ProductOrderStateChangeEvent","event":{"productOrder":{"id":"644ebb7d-ba3e-4f33-a6e4-ec740cbdce6a","externalId":"PO25500188","state":"completed","completionDate":"2023-12-15 14:24:25.201Z"}}}'| kafka-console-producer --broker-list kafka-cp-kafka-headless:9092 --topic ProductOrderStateChangeEvent
        
        # paste the copied mesage command in notepad
        
        # comnect to server
        # CTRL + Z - stop connection to server
        # other alternative servers are: .28, .25, .32 or .33 
        ssh 10.135.53.33
        
        # Get kafka container when ID changes is not needed aiways
        # we only need when the container id has changed in the next steps below
        docker ps --format "table {{.ID}}\t{{.Names}}" | grep kafka
        
        # launch rancher KAFKA message broker
        # Kafka container name: k8s_cp-kafka-broker_kafka-cp-kafka-2_bss5-
        docker exec -it 854a16569e76 bash
        
        # Paste the copied message command in the shell prompt and press enter
        
        # Wait for process to complete
        
        # Exit the shell
        exit
        ```
        

1. Get the New SIM Number from the most recent completed SIM request
2. Get the old SIM number from the completed SIM request before the one in Step 6
3. Use the script `update_old_and_new_sim_status.js` to complete

`partyinteraction` collection has type `SimChangeRequest`, sort by `statusChangeDate` desc

`ve_transaction_logs` collection we search by `referenceId` and we use the PO number fetch

1. Update old sim number resource status to Retired and operationState to Quarantine

### Completing a Termination Request with Error Code ending in 400 for Prepaid Numbers

1. Take the PO and verify in ve transaction logs, if it successful
2. If successful, i.e. status is 200. Follow the steps 5 in this section: **400, 402, 403 Forbidden Sim Swap Error Resolution,** to complete the request in Kafka
3. After completing Kafka, update the sim number of the affected number in DRM, search sim number using the value field in physical resources, update **resourceStatus** to `Retired` and **operationalState** to `Quarantine`, set endOperatingDate to the current date.
4. update the number in DRM logical resources collection, update **resourceStatus** to `Retired` and **operationalState** to `Quarantine`, set endOperatingDate to the current date.


## Completing a Suspension Request with Error Code ending in 400, 422 for Prepaid Numbers
1. Take the PO and verify in ve transaction logs, if it successful
2. If successful, i.e. status is 200. Follow the steps 5 in this section: **400, 402, 403 Forbidden Sim Swap Error Resolution,** to complete the request in Kafka
3. Check that the status of all child products is suspended
4. If all child products are `suspended`, we good to go
5. If all child products are not `suspended`, still need to get more info on this from Solomon

### How to get the  Kit Number for 302 Sim Swap Error Code

1. Connect to the Oracle DB
2. Run the query below:

```sql
select SIM_CATEGORY_CODE_V, IMSI_NUM_N IMSI, SIM_NUM_V ICCID, PUK1_NUM_V PUK1, KI_NUM_V KI, PIN2_NUM_N PIN2, PUK2_NUM_V PUK2, STATUS_V, PIN1_NUM_N PIN1
from gsm_sims_master where --(sim_num_v between    '8923301001010844776' and '8923301001010845765' );
--or sim_num_v between '8923301001012690763' and '8923301001012689765') ;
IMSI_NUM_N in
('620010445199896');
```

1. Copy KI and send in an Email, mention **[BSSDigitalOperations.GH@mtn.com](mailto:BSSDigitalOperations.GH@mtn.com)** 

[[Error Codes](https://www.notion.so/Error-Codes-efe43d9fc62f45c08dfa3e20fd13d561?pvs=21)](https://www.notion.so/Error-Codes-efe43d9fc62f45c08dfa3e20fd13d561?pvs=21)
