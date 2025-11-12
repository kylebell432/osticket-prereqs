**<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />


<h2>Video Demonstration</h2>

- ### [YouTube: What is OS Ticket][https://www.youtube.com](https://www.youtube.com/watch?v=tj4al4ytCf0)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>List of Prerequisites</h2>

- Microsoft Azure/ Virtual Machine
- Install (IIS, PHP Manager, Rewrite module, MySQL, VC_redist, HeidiSQL)
- osTicket-Installation-Files.zip – download (containing osTicket, PHP, MySQL, IIS tools, etc.).

<h2>Installation Steps</h2>

<p>
<img width="900" height="607" alt="image" src="https://github.com/user-attachments/assets/fe3c7c9a-7b75-46cf-844d-c7835e6c1756" />

</p>
<p>
At the Beginning there are a lot of things that are requied to install to allow osTicket to work. Also using a virtual machine makes sure that your not filling your personal machine with unnecessary cludder.

  (Need to be installed) Prepared Files → Installed IIS & Dependencies → Enabled IIS with CGI → Installed PHP Manager, Rewrite Module, VC_redist, and MySQL.
</p>
<br />
<img width="691" height="807" alt="image" src="https://github.com/user-attachments/assets/362c8d4c-d0f4-4734-9807-2a573a5016ab" />
</p>
Set Up PHP → Created C:\PHP → Unzipped PHP 7.3.8 into it → Registered php-cgi.exe in IIS → Restarted IIS.
</p>
<p>
<img width="768" height="697" alt="Screenshot 2025-11-09 155600" src="https://github.com/user-attachments/assets/2e1dca32-f636-4749-9375-c11718668743" />

</p>
<p>
You don't need to have knowledge of what you are installing (I dont) this is just a hurdle you have to get over to use os Ticket. Once all of the tools that need to be installed to sue os Ticket are complete you should be able to install it. To fully have access to using os Ticket some IIS extensions are not going to be enabled you will have to manually turn them on.
</p>
<br />

<p>
<img width="818" height="893" alt="Screenshot 2025-11-09 160355" src="https://github.com/user-attachments/assets/32f49eff-e947-42d4-ba47-3283f465516f" />

<img width="411" height="295" alt="Screenshot 2025-11-09 160604" src="https://github.com/user-attachments/assets/5b78a60d-314b-41ce-8477-81a0bafdb3e1" />

</p>
<p>
After all the extensions are enabled you can refresh your page and see that you are able to use all of the os features. There should only be a few more things to install and set up but by the end you should be able to use os Ticket as you please.
</p>
<br />**
