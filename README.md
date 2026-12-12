<p align="center">
<img width="2560" height="1638" alt="image" src="https://github.com/user-attachments/assets/50c5c86f-992b-4506-9ea4-3498244b9909" />
</p>

<h1>Virtual Private Networks in Azure VM</h1>
This project demonstrates how to create and access a Windows 10 virtual machine in Microsoft Azure, connect to a VPN, and compare public IP addresses and website locations.



<h2>Video Demonstration</h2>

- ### [YouTube: Azure Virtual Machines, Wireshark, and Network Security Groups](https://www.youtube.com)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Proton VPN
- WhatIsMyIPAddress.com

<h2>Operating Systems Used </h2>

- Windows 11 

<h2>Overview of Steps</h2>

- Step 1-3 Create Virtual Machine in Azure
- Step 4 Connect through Remote Desktop
- Step 5-6 Install and Test Proton VPN
- Step 7-8 Delete Azure Resources

<h2>Walkthrough Demonstration</h2>

<p>
1. Check My Local IP Address
<img width="1905" height="905" alt="image" src="https://github.com/user-attachments/assets/a20b6456-76d2-4a65-a9d6-c67412e88d7a" />
</p>
<p>
Show WhatIsMyIPAddress open on your personal computer. Record the IP privately; redact it in the portfolio. On my personal computer, open a web browser.

Visit WhatIsMyIPAddress.com.

Record the displayed public IP address and location for comparison.
</p>
<br />

<p>
2. Create an Azure Resource Group
<img width="1916" height="912" alt="image" src="https://github.com/user-attachments/assets/00ea974c-6103-4150-ac47-90bd473fb088" />
<img width="1916" height="881" alt="image" src="https://github.com/user-attachments/assets/4a43e887-999b-40e7-80b4-fdc728c5ebe7" />
</p>
<p>
Show your new RG-VPN-Lab resource group in Azure. Sign in to the Azure Portal.

Search for Resource groups.

Select Create.

Enter RG-VPN-Lab as the resource group name.

Select a region in a different country from my current location, if available.

Select Review + Create, then Create.
</p>
<br />

<p>
3. Create a Windows 10 Virtual Machine
<img width="1919" height="914" alt="image" src="https://github.com/user-attachments/assets/0170f76f-cb59-494a-985b-f7afa8d22d55" />
</p>
<p>
Show the VM overview and its selected region in Azure. In the Azure Portal, search for Virtual machines.

Select Create, then Azure virtual machine.

Select the RG-VPN-Lab resource group.

Enter VPN-Windows10 as the virtual machine name.

Choose an available Windows 10 image and an eligible VM size.

Create a username and password.

Allow RDP access only from my own public IP address.

Select Review + Create, then Create.
</p>
<br />

<p>
4. Connect to the Virtual Machine
<img width="1927" height="909" alt="image" src="https://github.com/user-attachments/assets/0276ba62-6bf9-4b83-820e-3637fa4ca242" />
<img width="424" height="272" alt="image" src="https://github.com/user-attachments/assets/0d9ee4f5-1981-4e39-9cd8-4019836ed81a" />
<img width="468" height="420" alt="image" src="https://github.com/user-attachments/assets/6d97bb5d-8e5f-4f17-973e-941fc8d8b082" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2100553d-f3f0-4a40-b06e-5ac0ae93f11d" />
</p>
<p>
Show the Windows desktop running inside your Azure VM. Open the virtual machine in the Azure Portal.

Select Connect, then RDP.

Download the RDP file and open it.

Enter the VM username and password when prompted.
</p>
<br />

<p>
<img width="1919" height="1036" alt="image" src="https://github.com/user-attachments/assets/eb5804f5-3c76-4cdd-91e2-41e2b11ad222" />
</p>
<p>
  Once connected, open a browser inside the virtual machine.

Visit WhatIsMyIPAddress.com and record the displayed IP address and location.

Show the IP lookup from inside the VM, with private information hidden.
<br />

<p>
5. Install and Connect to Proton VPN
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2fc8c5d3-6c71-40dc-8904-5f5e91510e50" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/22a5e6ce-c43b-4687-85a6-346a4736d705" />
<img width="1918" height="1079" alt="image" src="https://github.com/user-attachments/assets/ddbc0021-82f6-426b-a196-f37483f8021c" />

</p>
<p>
Show the Proton VPN application installed inside the VM. On my personal computer, visit Proton VPN and create a free account.

Inside the virtual machine, visit Proton VPN's Windows download page.

Download and install the Windows application.

Open Proton VPN and sign in.

Connect to an available server in a different country.

Visit WhatIsMyIPAddress.com again and record the new IP address and location.
</p>
<br />

<p>
<img width="1919" height="1025" alt="image" src="https://github.com/user-attachments/assets/426ce917-e434-47b7-86b0-39a17f7ea5ba" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/932570cc-f12a-4af4-96f5-a797cb241a0d" />

</p>
<p>
Show Proton VPN connected to your selected country.
</p>
<br />

<p>
6. Compare Website Locations and Clean Up
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/5a910c2c-2525-4e13-b1fd-bf608b424db4" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/bb665a6f-7bc3-435f-bd15-5ecdc518fd27" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/546d1321-727d-4c81-8126-f763ddb2ff9a" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/0dbf6c87-51fe-4609-9d6a-671a3f0b5372" />

</p>
<p>
Show differences in Google, Amazon, or Disney with the VPN connected. While connected to the VPN, visit Google and Amazon.

Observe any differences in language, regional content, or website location.

Disconnect the VPN and compare the results.


</p>
<br />

<p>
<img width="1919" height="916" alt="image" src="https://github.com/user-attachments/assets/cee47be5-f50d-48b2-80ff-c7728247d78e" />
</p>
<p>
Return to the Azure Portal.

Open Resource groups, select RG-VPN-Lab, and select Delete resource group.

Enter the resource group name to confirm deletion.

Verify that the resource group no longer appears.
Show that your resource group has been deleted.
</p>
<br />

