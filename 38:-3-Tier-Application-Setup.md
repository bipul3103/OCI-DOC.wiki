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

