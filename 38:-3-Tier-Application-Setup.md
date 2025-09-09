# Login to the application which is in private subnet.

First go to the bastion server and download the telnet by _yum install telnet_ --> then try to perform the telnet operation when its not working go the hubvcn2 security and check the egress rule --> then got to the subnet app in spoke vcn 172 and check the ingress rule and add the tcp rule with hub2vcn cidr --> add the routing Drg rule in both the vcn hub as well as spoke --> Now move to _cd keys_ then _vi privkey2.pem_ paste the private key then run _chmod 600 privkey2.pem_ and then  run _ssh -i /root/keys/privkey2.pem opc@172.16.2.173_


<img width="956" height="341" alt="image" src="https://github.com/user-attachments/assets/56146ea0-f5a9-48e0-977d-a2db601751a6" />

<img width="962" height="370" alt="image" src="https://github.com/user-attachments/assets/0722d407-e64f-4048-97df-2a64c75e8a8f" />

<img width="962" height="380" alt="image" src="https://github.com/user-attachments/assets/afed74ed-013a-4ffb-8017-1bacfdcb1c93" />

<img width="969" height="413" alt="image" src="https://github.com/user-attachments/assets/3cd18e6b-6746-4baf-a8b3-d878285761b7" />

<img width="959" height="422" alt="image" src="https://github.com/user-attachments/assets/04b69bca-ca1b-4edf-9853-f574ac0c01de" />

<img width="656" height="247" alt="image" src="https://github.com/user-attachments/assets/e20d8954-c343-4209-ae1b-b393deefca4e" />

<img width="841" height="74" alt="image" src="https://github.com/user-attachments/assets/f8ce45cb-9321-4f0c-8452-30663d23fc24" />

<img width="965" height="504" alt="image" src="https://github.com/user-attachments/assets/2e4e8c59-b7be-428e-8702-c498287420fd" />

<img width="722" height="106" alt="image" src="https://github.com/user-attachments/assets/1b96ee0d-caf5-4bbc-b664-0bec3f36146f" />

## Now creating the web tier the LOAD BALANCER 

The website is not opening as it doesn't have public ip --> Now to resolve the issue we will use the last layer which is web layer which is known as LOAD BALANCER --> Go to network there is a option load balancer select that and then there are 2 options load balancer and another is network load balancer click on load balancer and then create load balancer --> Give name amazon2-lb then choose Public or private we can create both the load balancers private is for company's internal website like allsec or amazonchime --> now we will choose bandwidth maximum application run on minimum 10 and maximum 100  bandwidth --> Now we have to choose the network where the vcn will be spoke vcn 172 and subnet will be subnet lb which is public--> Now we will not make any change

<img width="954" height="333" alt="image" src="https://github.com/user-attachments/assets/2c64755d-6ef0-45af-ac1a-35f28b13979b" />

<img width="959" height="266" alt="image" src="https://github.com/user-attachments/assets/b13c02d7-dd28-4b4c-b069-eade2c314724" />

<img width="959" height="344" alt="image" src="https://github.com/user-attachments/assets/23f9d23a-5f40-49e6-96a7-c0f559f315c8" />

<img width="959" height="174" alt="image" src="https://github.com/user-attachments/assets/27c6824c-bb05-490b-85d6-ab84c600cff9" />

<img width="956" height="359" alt="image" src="https://github.com/user-attachments/assets/45bbaa9c-e2a9-49a3-8b68-4c6c3e5309df" />

Now we will move to next --> there are 2 options Weighted round robin and Least connections in 97% cases Weighted round robin is used --> select Weighted round robin amazon-compute and select instance amazon2 --> 

<img width="957" height="389" alt="image" src="https://github.com/user-attachments/assets/01b96b54-824a-49b2-92f0-192a3dcc6ede" />

<img width="925" height="146" alt="image" src="https://github.com/user-attachments/assets/d6784c63-0f24-46a4-a7ff-3290d50c846b" />

<img width="959" height="418" alt="image" src="https://github.com/user-attachments/assets/d4032700-3b48-4134-a0f4-33d57bc9c7f7" />






  