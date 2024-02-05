### Usually this request would come as shown in the screenshot below:

![Sample failed starter pack request](https://prod-files-secure.s3.us-west-2.amazonaws.com/b74163e6-9620-4f06-a6cc-edce9021aad4/b42a491b-8f1e-452d-a892-bf6a997c3bb3/Screenshot_2023-10-31_151750.png)

Sample failed starter pack request

### Tools Needed

1. Oracle SQL Developer
2. MongoChef / Studio 3T
3. You would also need the credentials to connect to the database servers in step 1 and 2

### Resolution Steps

Whenever it fails..

1. check in CBS
STARTER_PACK_SERIAL_NUM_V,MOBILE_NUMBER_V,SIM_NUMBER_V,PROV_RESPONSE_V,STATUS_V from   GSM_STARTER_PACK_DTLS where  MOBILE_NUMBER_V IN    ('530427216')
2. Check in DRM
3. If MSISDN is created as SPACK in CBS.. then it should be SPACK in DRM as well. (attached mail)
4. Create SPACK in DRM
5. After creation user can try it in DCLM.