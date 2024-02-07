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