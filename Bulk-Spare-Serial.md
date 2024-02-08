# Expand Serials and Spare into a Category

![The sample request looks like this](https://prod-files-secure.s3.us-west-2.amazonaws.com/b74163e6-9620-4f06-a6cc-edce9021aad4/77752ac7-4216-4d95-ba28-fa1d6a399b60/Untitled.png)

The sample request looks like this

### Sample File Shared

[[QUICK_CRED.xlsx](https://prod-files-secure.s3.us-west-2.amazonaws.com/b74163e6-9620-4f06-a6cc-edce9021aad4/6b6ce7dc-b2b3-46d8-82b1-a14fad595433/QUICK_CRED.xlsx)](https://prod-files-secure.s3.us-west-2.amazonaws.com/b74163e6-9620-4f06-a6cc-edce9021aad4/6b6ce7dc-b2b3-46d8-82b1-a14fad595433/QUICK_CRED.xlsx)

### Steps for Expanding Serial

1. Copy all serials and prefix with 8923301, you can use the node.js script in VS code to achieve this.
2. Run the query below in Oracle DB, replace the serial number in the SQL clause with the serial numbers in Step 1

```sql
select SIM_CATEGORY_CODE_V, IMSI_NUM_N IMSI, SIM_NUM_V ICCID, PUK1_NUM_V PUK1, KI_NUM_V KI, PIN2_NUM_N PIN2, PUK2_NUM_V PUK2, STATUS_V, PIN1_NUM_N PIN1
from gsm_sims_master 
where SIM_NUM_V in ('8923301001023345373', '8923301001023345373');
```

1. Check the `STATUS_V` column value  for all the serial
2. If the `STATUS_V` column value is `F` for all serials continue with the steps below:
    1. Export the data in Excel format
    2. Open the exported file, and delete the `STATUS_V` and `PIN 1` column
    3. Open the exported file, since the `STATUS_V` column is `F`, we can add two new columns to the Excel file: `resourceStatus` and `operationalState` with the values `Available` and `Functional` respectively for all the serials.

### Steps for Sparing Numbers into a Category

1. Search for all the numbers in logical resources in Mongo DB and ensure that the number is spared, `resourceStatus`  to `Available`  and `operatingState`  to `Functional`

```sql
# Find the number
select * from gsm_mobile_master where mobile_number_v in ('531100306');

# Refer to the DRM Portal for the right category mentioned in the request and update category
update gsm_mobile_master        
set CATEGORY_CODE_V = 'NORN',
STATUS_V = 'F'
Where mobile_number_v in ('531100306');
```

- **NB:** Also take note for postpaid numbers, the `mobile_type_v` value should be `P`, if it's set to `G`

- Search for the number in DRM using the screenshot above to confirm the category
- If the number is in right category in DRM, don't do anything
- If the number is not in the right category in DRM, change the category using the Bulk Action feature in DRM
 - You create a file with only the msisdn, name the header `value` and save file as `.csv`
 - On the bulk action page, upload the file and click proceed
 - On the next page, choose the existing category e.g. NORCC
- and also choose the new category e.g. NORN and continue with the upload process

- After uploading check the `status_v` column and `mobile_type_v` column is set to the right value. for postpaid mobile_type_v = `P` and others is `G`
- Also check the resourceStatus and operationalState in logical resources is `Available` and `Functional` respectively.


## Sparing Invalid Serials

If Serial is invalid

check in CBS (oracle) if serial are present using the query below.......

```sql
select SIM_CATEGORY_CODE_V, IMSI_NUM_N IMSI, SIM_NUM_V ICCID, PUK1_NUM_V PUK1, KI_NUM_V KI, PIN2_NUM_N PIN2, PUK2_NUM_V PUK2, STATUS_V, PIN1_NUM_N PIN1
from gsm_sims_master where --(sim_num_v between    '8923301001010844776' and '8923301001010845765' );
--or sim_num_v between '8923301001012690763' and '8923301001012689765') 8923301004485771003 8923301004485771003; 
    SIM_NUM_V in
('8923301003977427710', '8923301003977427728');
```

if serials are present

Upload the serials to DRM


## For White Sim Upload Sparing


1. If you check the number in DRM and the `resourceStatus` is `Retired`, and `operationalState` is `Quarantine`, send the message below to the requester:

```txt
Hi @Vincent Opata [ MTN Ghana ] - Number is in Quarantine status. To re-use please get approval from IT OPS team.
``