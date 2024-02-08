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


## For White Sim Upload


1. If you check the number in DRM and the `resourceStatus` is `Retired`, and `operationalState` is `Quarantine`, send the message below to the requester:

```txt
Hi @Vincent Opata [ MTN Ghana ] - Number is in Quarantine status. To re-use please get approval from IT OPS team.
``