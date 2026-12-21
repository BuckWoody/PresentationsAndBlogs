# Workshop: Shut The Front Door

#### <i>A Security Course from Buck Woody and David Seis</i>

<p style="border-bottom: 1px solid lightgrey;"></p>

<img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/textbubble.png"> <h2>00 Pre-Requisites</h2>

The "Shut The Front Door" workshop is taught using the following components, which you will install and configure in the sections that follow. 

>REMINDER: If you do not have a backup of your current system make one now. Otherwise you are free to just take notes as you go through the course. Do not make any changes to your system if you do not have a backup. 

For this workshop, you will use Microsoft Windows 11 as the base workstation, although Apple and Linux operating systems can be used in production, and the data-layer module later in this course covers Linux-hosted PostgreSQL as well. You can <a href="https://www.microsoft.com/en-us/software-download/windows11" target="_blank">download a Windows 11 evaluation or installation image for VirtualBox, Hyper-V, VMWare, or Parallels for free here.</a> 
You can also <a href="https://azure.microsoft.com/en-us/pricing/free-services" target="_blank">deploy a virtual machine in the cloud using a free trial of Microsoft Azure here</a>. 

The other requirements are:

- **Windows Security** (built into Windows 11): This workshop uses the built-in Windows Security app to review virus and threat protection, account protection, firewall, and device security settings. No download is required; Module 02 walks through where to find it and what to check. Microsoft's own guidance is that this built-in protection is enough for most users and recommends against running it alongside a second, third-party antivirus product.

- **Microsoft Safety Scanner**: An on-demand scanning tool you can use in addition to Windows Security to find and remove malware already on a system. You can <a href="https://learn.microsoft.com/en-us/defender-endpoint/safety-scanner-download" target="_blank">download the current build from Microsoft for free here.</a> It does not replace real-time antivirus protection and expires 10 days after download, so re-download it each time you use it.

- **Microsoft Malicious Software Removal Tool (MSRT)**: A small, targeted, monthly-updated tool for removing a short list of the most common and prevalent malware families. <a href="https://support.microsoft.com/en-us/topic/890830" target="_blank">Read more about it and how it is delivered here.</a> It is complementary to, not a replacement for, Windows Security.

> NOTE: The Microsoft Assessment and Planning (MAP) Toolkit, previously referenced in earlier versions of this workshop, has been retired by Microsoft (development ended in 2019 and the download page now states there is no support available for it). For hardware/software inventory and migration assessment, Microsoft now points customers to <a href="https://learn.microsoft.com/en-us/azure/migrate/migrate-services-overview" target="_blank">Azure Migrate</a>, or for a quick local inventory you can use the built-in <a href="https://learn.microsoft.com/en-us/windows/win32/msi/system-information" target="_blank">System Information tool (msinfo32)</a> and PowerShell, both covered in Module 02.

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/geopin.png"><b >Next Steps</b></p>

Next, Continue to <a href="Module01.md" target="_blank"><i> 01 - Module</i></a>.
