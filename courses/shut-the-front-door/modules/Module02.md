# Workshop: Shut The Front Door

#### <i>A Security Course from Buck Woody and David Seis</i>

<p style="border-bottom: 1px solid lightgrey;"></p>

<img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/textbubble.png"> <h2>Module 02: Basic Security Tools</h2>

In this module you'll cover using the basic security tools that are avaliable in the Microsoft Windows operating system, and recommended for using in monitoring and protecting your systems. 

In each module you'll get more references, which you should follow up on to learn more. Also watch for links within the text - click on each one to explore that topic.

You'll cover these topics in this Module of the workshop:
<dl>
  <dt><a href="#WindowsUpdate" target="_blank">2.1 - Windows Update</a></dt>
  <dt><a href="#WindowsSecurity" target="_blank">2.2 - Windows Security</a></dt>
  <dt><a href="#Inventory" target="_blank">2.3 - Asset Inventory (MAP Toolkit Retired)</a></dt>
</dl>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<br>
<h2 id="WindowsUpdate"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">2.1 Windows Update</h2>

<p>Maintaining an updated system is important for avoiding many security vulnerabilities, and is one of the simplest and yet most often overlooked security vectors. In the Microsoft Windows operating system, the "System Update" tool is responsible for assessing the current state of the computer and updating it for performance, capability, and security aspects. You can make various changes to the behavior of the frequency, source, and application of these patches. For software from Microsoft, the System Update can also check patches for those deployments as well if desired.</p>

> NOTE: Your organization may have a central policy, method or process for updating the operating system and any software installed on workstations. Ensure that you are not violating any of those polcies or processes prior to continuing. 

More information on the [Windows Update settings is here](https://learn.microsoft.com/en-us/windows/deployment/update/waas-wu-settings). You should understand the settings it has, and how it affects a system before you run it. 

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/point1.png"><b>Activity: Update a Windows System</b></p>
<br>

<p>In this Activity you will check the settings for Windows Update, and use it to identify any pending updates and to apply them.</p>

> NOTE: Do NOT apply any changes to a system that does not have a current backup. While updates are generally safe, there are circumstances where an update to a driver or DLL can damage a functional system. Making changes without a backup can permanently damage a system, or render it unable to boot. If you are uncertain about the backup status of the workstation you are using for this course, use the steps below only as a review - do not proceed without a backup.

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>

<p>In this step you will use Windows Update to maintain a secure system.</p>

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png"> Press the Winodws key to open the search function. Type "Windows Update" and open the Settings app that checks for updates.</p>  
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png"> In the case where the updater displays that there are pending updates, apply them. 
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png"> In the case where the updater displays that all updates are current, click the option to "Search for updates" to ensure that message is current.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png"> In the case of an error when trying to apply updates, follow the steps <a href="https://support.microsoft.com/en-us/topic/18b693b5-7818-5825-8a7e-2a4a37d6d787">in this Microsoft Support article to correct them</a>.</p>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<h2 id="WindowsSecurity"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">2.2 Windows Security</h2>

The Windows Security application can help ensure your computer is protected from many vulnerabilities. The following areas are covered in this tool:

- Virus and threat protection: Information and access to antivirus, ransomware protection, and settings and notifications including Controlled folder access and sign-in to Microsoft OneDrive.
- Account protection: Information and access to sign-in and account protection settings.
- Firewall and network protection: Information and access to firewall settings, including Windows Defender Firewall.
- Application and browser control: Controls Windows Defender SmartScreen settings, Smart App Control (which blocks untrusted or unsigned apps on a clean Windows 11 install), and Exploit protection mitigations.
- Device security: Provides access to built-in device security settings.
- Device performance and health: Information about drivers, storage space, and general Windows Update issues.
- Family options: Includes access to parental controls along with tips and information for keeping kids safe online.

> NOTE: Do NOT apply any changes to a system that does not have a current backup. While updates are generally safe, there are circumstances where an update to a driver or DLL can damage a functional system. Making changes without a backup can permanently damage a system, or render it unable to boot. If you are uncertain about the backup status of the workstation you are using for this course, use the steps below only as a review - do not proceed without a backup. Your organiation may have a different system to perform these functions, so follow those requirements, processes and instructions if they are in place.

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/point1.png"><b>Activity: Windows Security Configuration</b></p>

<p>Configuring Windows Security eanbles features such as virus scanning, account protection, firewall and network, browsing, and device security.</p>

<br>
<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>
<p>The steps that follow will configure virus and threat protection on your system.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Press the Windows key to start the search function, and type <i>"Windows Security"</i>.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Click Virus & Threat Protection.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Ensure the Virus & threat protection updates are current is important for blocking up-to-date malware.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Check the Virus and threat protection settings to ensure real-time protection is on, as well as tamper protection, cloud delivered protection and automatic sample submission.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Run a full scan to check the health of your device.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Watch <A href="https://www.microsoft.com/en-us/videoplayer/embed/RE3FifU">This video from Microsoft</a> to help understand the role of virus and threat protection. </p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>
<p>In this activity you will configure account protection.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Click <i>Account Protection</i></p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Using Windows Hello or another Multi-factor Authentication (security key, biometrics, etc.) will help protect your device and account. <a href="https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-defender-security-center/wdsc-account-protection">Review this feature here</a> and/or watch <a href="https://www.microsoft.com/en-us/videoplayer/embed/RE3FkR8">an overview here.</a></p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>
<p>In this step you will configure firewall and network protection.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Click Firewall & Network Protection</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Turn the firewall on if it is not already (and there is not 3rd party firewall enabled.)</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Watch <A href="https://www.microsoft.com/en-us/videoplayer/embed/RE3Fq1Y">This video from Microsoft</a> to help understand the role of the firewall. </p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>
<p>In this step you will configure application and browser control.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Click App & Browser Control</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Ensure reputation-based protections are all enabled.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Ensure Exploit protection settings are all "On" by Default (except image randomization)</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  On a clean Windows 11 install, check whether <a href="https://www.microsoft.com/en-us/windows/learning-center/windows-11-security-features">Smart App Control</a> is on. It blocks apps without a trusted signature or good reputation from running at all. It can only be turned on from a clean install (or, on recent updates, toggled by an admin without reinstalling) — if it's already off on an existing machine you can't simply flip it back on.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Consider using Microsoft's Defender Application guard with Edge for a very secure browsing environment. (not avaliable on all devices)</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Watch <A href="https://www.microsoft.com/en-us/videoplayer/embed/RE4rsD6">This video from Microsoft</a> to help understand the role of application and browser control. </p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>
<p>In this step you will configure device security settings.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Click <i>Device Security</i></p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  If your device has the appropriate hardware you have choices outlined in <a href="https://www.microsoft.com/en-us/videoplayer/embed/RE4qLzU">this video</a></p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>
<p>In this activity you can check the your device's health and get an overview.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Click Device performance and health - check to see if there are any issues and then watch <a href="https://www.microsoft.com/en-us/videoplayer/embed/RE3F7Sk">this video</a></p>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<h2 id="Inventory"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">2.3 Asset Inventory (MAP Toolkit Retired)</h2>
<p>You can't secure what you don't know you have. Earlier versions of this workshop used the Microsoft Assessment and Planning (MAP) Toolkit to inventory systems on a network. <b>Microsoft retired the MAP Toolkit</b> — development ended in 2019 and its current download page states there is no support available for the application. Use the following tools instead, depending on scale.</p>

> NOTE: You may need Domain or Local system administrator rights to perform some of these scans, so ensure you coordinate with your organization's IT Team. 

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/point1.png"><b>Activity: Inventory your system</b></p>
An accurate hardware and software inventory is the foundation for patching, vulnerability management, and knowing your attack surface.

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>
In this step you'll inventory a single system with built-in tools, and learn where to look for inventorying many systems at once.

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  For a single system: press the Windows key, search for <i>"System Information"</i> (msinfo32), and review the hardware and software summary it produces.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  For a scriptable software inventory, <a href="https://devblogs.microsoft.com/scripting/use-powershell-to-find-installed-software/">use the PowerShell commands described here</a> to list installed applications and versions.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  For inventorying and assessing many systems on a network (what MAP Toolkit used to do), use <a href="https://learn.microsoft.com/en-us/azure/migrate/migrate-services-overview" target="_blank">Azure Migrate</a>, Microsoft's current tool for discovery, assessment, and migration planning across a fleet of servers.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  To find and prioritize vulnerabilities across your inventoried devices, review <a href="https://learn.microsoft.com/en-us/defender-vulnerability-management/defender-vulnerability-management" target="_blank">Microsoft Defender Vulnerability Management</a>.</p>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<br>
<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/owl.png"><b>For Further Study</b></p>
<ul>
    <li><a href="https://www.microsoft.com/en-us/windows/learning-center/windows-11-security-features" target="_blank">Windows 11 security features overview (Microsoft)</a></li>
    <li><a href="https://learn.microsoft.com/en-us/windows/security/book/application-security-application-and-driver-control" target="_blank">Windows application and driver control, including Smart App Control (Microsoft Learn)</a></li>
    <li><a href="https://learn.microsoft.com/en-us/defender-vulnerability-management/defender-vulnerability-management" target="_blank">Microsoft Defender Vulnerability Management</a></li>
</ul>

Next, Continue to <a href="Module03.md" target="_blank"><i>Module 03: Security Processes and Procedures</i></a>.
