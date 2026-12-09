# On-premises-Active-Directory-Deployed-in-the-Cloud-Azure-
Today I learned how to implement an on-premises Active Directory within an Azure VM. This showcases how I went ahead & implement it.

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services

<h2>Operating Systems Used </h2>

- Windows Server 2025 Datacenter
- Windows 11 Pro (25H2)

<h2>High-Level Deployment and Configuration Steps</h2>

- Created VM in Azure and set Client-1's DNS
- Installed Active Directory and set up a Remote Desktop with users
- Restarted and logged back in as a created employee and admin access file designation
- Added Client-1 to the VM domain in Active Directory

<h2>Deployment and Configuration Steps</h2>

<p>
<img width="1439" height="947" alt="Capture" src="https://github.com/user-attachments/assets/18606753-4ec5-494b-9ac6-1b453750a8e7" />
</p>
<p>
To begin, I started by creating the VM server and configuring the Active Directory services
</p>
<br />

<p>
<img width="1337" height="1008" alt="Capture2" src="https://github.com/user-attachments/assets/2f4b5ce0-b3d9-49b9-9153-790b0222610a" />
</p>
<p>
Next, I set the domain modifications to deploy controller options within Active Directory
</p>
<br />

<p>
<img width="737" height="520" alt="Capture3" src="https://github.com/user-attachments/assets/29080082-8977-4c30-bc50-c3fa174166c2" />
</p>
<p>
Here, I created the user with admin designations within Active Directory
</p>
<br />
<p>

<img width="1290" height="1079" alt="Screenshot 2026-12-08 154939" src="https://github.com/user-attachments/assets/c71680ee-631f-437c-aa82-c7bbfebe3ef9" />
</p>
<p>
Finally, I gave Client-1 the proper domain to replicate the new user login capability 
</p>
<br />
