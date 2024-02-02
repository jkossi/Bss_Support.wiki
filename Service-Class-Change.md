### CONVERT NORMAL TO BROADBAND 
cd dm/data
 ----------FOR FTTX_BROADBAND-----------------
check number on product table check on the PR id's of number (Main & Child) 
create fttx (cat broadbandservices.txt >> fftx_broadbandservices.txt) 
arrange  the PR id's in order input in txt file (vi fftx_broadbandservices.txt) 
cd ../liveupdatescripts/ 
python3 broadbandservices_fttx.py 
python3 broadband_service_update_415SSDP.py 


------------FOR WTTX_BROADBAND---------------- 
check number on product table check on the PR id's of number (Main & Child) 
create wttx (cat broadbandservices.txt >> wttx_broadbandservices.txt) 
arrange the PR id's in order input in txt file (vi wttx_broadbandservices.txt)
cd ../liveupdatescripts/ 
python3 broadbandservices_wttx.py 
python3 broadband_service_update_416SSDP.py

