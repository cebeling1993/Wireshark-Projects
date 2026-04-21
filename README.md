Started with first opening Wireshark and using Wifi to analyze traffic
<img width="1261" height="898" alt="image" src="https://github.com/user-attachments/assets/8240b65e-6d9d-4bef-a6e9-03c9cb52efdd" />

Each row is you see is a packet
<img width="882" height="170" alt="image" src="https://github.com/user-attachments/assets/6e8f9f43-0a64-4c46-a65d-dd3bb278a941" />

To see the conversations press the Red button to stop the packet capture and go to statitiscs on top of the page.
<img width="312" height="177" alt="image" src="https://github.com/user-attachments/assets/539594e1-da02-40a7-989e-2d5bad3d863a" />

For example I can see my IP Address on my wifi conversations.
<img width="272" height="122" alt="image" src="https://github.com/user-attachments/assets/67f69349-04e0-4296-857a-2682b914dd5d" />

<img width="435" height="135" alt="image" src="https://github.com/user-attachments/assets/9b118b51-b01b-452e-af9d-6a31822999a4" />

For this purpose, we filter my Ip Address on any packets send to any address.
<img width="435" height="135" alt="image" src="https://github.com/user-attachments/assets/beb5a66e-d323-4d01-8e1c-a0aa76efdad8" />

<img width="433" height="127" alt="image" src="https://github.com/user-attachments/assets/1cd53590-40a4-46ba-b396-fe43997eb241" />

<img width="433" height="127" alt="image" src="https://github.com/user-attachments/assets/7c47eca5-3958-4f47-9178-b28996411f55" />

I re-ran wireshark to capture for common attacks using insecure protocols such as http and filtered it by that protocol
<img width="398" height="124" alt="image" src="https://github.com/user-attachments/assets/0652c5a0-5a5e-40a5-8085-bc502c77152a" />

I can click on any packet and it will display the information on the lower left-hand side.
<img width="672" height="178" alt="image" src="https://github.com/user-attachments/assets/ddf93fa0-b183-4366-a297-1367b2615320" />

For the following I can follow for example the UDP stream by right clicking on a packet see the following information.
<img width="801" height="887" alt="image" src="https://github.com/user-attachments/assets/620182f1-6981-44b9-874e-fa3cf173a7af" />

I can also filter on secure traffic based on protocols such tcp and filterit on port 80
<img width="437" height="109" alt="image" src="https://github.com/user-attachments/assets/c55ab7d0-897f-45a2-a55f-3366a2422c51" />

<img width="574" height="126" alt="image" src="https://github.com/user-attachments/assets/f46bf109-225f-4502-80cc-b1fe0385558d" />

<img width="203" height="491" alt="image" src="https://github.com/user-attachments/assets/68e53fb4-6ab4-4859-8d7c-941dfa9dae0d" />

I can then use coloring rules to help find certain protocols to make it easier to find and filter the traffic.
<img width="856" height="779" alt="image" src="https://github.com/user-attachments/assets/bcfbfb0a-a582-4c7c-9042-fa579818a72e" />
