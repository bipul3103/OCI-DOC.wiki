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

Now we will move to next --> there are 2 options Weighted round robin and Least connections in 97% cases Weighted round robin is used --> select Weighted round robin amazon-compute and select instance amazon2 --> Now select the port 5000 instead of port 80 to make the website more secure --> Now we will choose the port 80 for TCP for health checkup if we will go for http it will go to layer 7 we need it to be a checkup till layer 4 --> Now we have to select the backend --> amazon2lb-backend and the for security list always select manually option -->  for Session persistence select  Disable session persistence 

<img width="957" height="389" alt="image" src="https://github.com/user-attachments/assets/01b96b54-824a-49b2-92f0-192a3dcc6ede" />

<img width="925" height="146" alt="image" src="https://github.com/user-attachments/assets/d6784c63-0f24-46a4-a7ff-3290d50c846b" />

<img width="959" height="418" alt="image" src="https://github.com/user-attachments/assets/d4032700-3b48-4134-a0f4-33d57bc9c7f7" />

<img width="952" height="200" alt="image" src="https://github.com/user-attachments/assets/2277fb3c-ecda-4645-a3ca-a6d078f85326" />

<img width="953" height="172" alt="image" src="https://github.com/user-attachments/assets/2e64d5b0-34eb-4714-8fa2-12be328cf85d" />

<img width="953" height="301" alt="image" src="https://github.com/user-attachments/assets/b8028129-9614-4167-99c4-0b00969708bc" />

Now we have to configure the listener --> give name and select http as we are working on 80 port 

<img width="969" height="420" alt="image" src="https://github.com/user-attachments/assets/37309f10-7d45-4080-bfa7-753c00fff56f" />

Now we will error logs we will enter time 90 days --> access logs select all type of logs time 90 days --> Next we are creating it --> 

<img width="936" height="323" alt="image" src="https://github.com/user-attachments/assets/ed569bda-c960-45bc-913a-3697fec7ed60" />

<img width="951" height="297" alt="image" src="https://github.com/user-attachments/assets/fade8e90-d76b-43dc-a806-d9f9e1901ff7" />

<img width="972" height="437" alt="image" src="https://github.com/user-attachments/assets/73c75ca0-d876-4d63-bc95-1b115530514a" />

<img width="959" height="391" alt="image" src="https://github.com/user-attachments/assets/5ca29fa5-4d27-4bcb-af2b-d79a318d412b" />

<img width="959" height="212" alt="image" src="https://github.com/user-attachments/assets/e2c2f527-ba66-4345-ba26-fe6a97af73f7" />

Now we have to configure it open the load balancer we created --> when we hit the website http://150.230.173.12 it asks to listen on port 80 and redirect the traffic to backend set --> In backend set there is backend running on port 5000 --> Getting the error while opening the website --> Now check the connectivity from web tier to application tier --> Now go the ingress rule of subnet-lb security rules --> In in ingress rule of subnet-lb sl the tcp 80 port and cidr 0.0.0.0/0 is allowed hence there is no issue from internet to take traffic --> The egress rule to send the traffic from web tier to app tier is also allowed  --> Now we have to go the app layer --> Now go to subnet-app security rules --> Add the ingress rule in subnet-app with CIDR of subnet-lb and 5000 port --> check the egress rule too of subnet-app all ports are allowed to send traffic to DB --> No go to the subnet-db to see whether the  subnet-db is listening on port 1522 or not --> hence added the rule cidr 172.16.2.0/24 of subnet app and added the port 1522 --> now the load balancer health is ok -->  Now the app is running well on the lb ip and port -->  

<img width="959" height="380" alt="image" src="https://github.com/user-attachments/assets/71a73544-acf3-4b29-a19d-519b23ee7a6e" />

<img width="958" height="293" alt="image" src="https://github.com/user-attachments/assets/7cbd467e-66e1-4848-ba3b-f3047db5286c" />

<img width="959" height="298" alt="image" src="https://github.com/user-attachments/assets/c46e4c42-89ea-424d-93d8-e5ed8c722004" />

<img width="959" height="269" alt="image" src="https://github.com/user-attachments/assets/e3305d02-e138-4240-93d7-8fd2b6b8b729" />

<img width="962" height="365" alt="image" src="https://github.com/user-attachments/assets/1c50f851-af38-4278-8847-b85cf2bfc118" />

<img width="975" height="454" alt="image" src="https://github.com/user-attachments/assets/26223a9d-2105-48ad-8625-530e7b828c6d" />

<img width="961" height="307" alt="image" src="https://github.com/user-attachments/assets/b198d917-8094-4f79-9f35-b1b03f570f48" />

<img width="959" height="410" alt="image" src="https://github.com/user-attachments/assets/c9ec1063-5cd7-4145-976a-f9d58b2ae49e" />

<img width="956" height="408" alt="image" src="https://github.com/user-attachments/assets/361c75e6-7d48-4a42-9172-1f25322513bf" />

<img width="959" height="382" alt="image" src="https://github.com/user-attachments/assets/cc266fb5-c5b2-4b0d-80c7-f8806802b070" />

<img width="959" height="430" alt="image" src="https://github.com/user-attachments/assets/ae8abf6b-53b9-4081-801c-40a41235f61a" />

<img width="959" height="402" alt="image" src="https://github.com/user-attachments/assets/178c8e23-96cc-4ab6-8193-702a1b1788d9" />

<img width="957" height="316" alt="image" src="https://github.com/user-attachments/assets/f4843f80-2766-4594-bef3-c23370a12d25" />









  