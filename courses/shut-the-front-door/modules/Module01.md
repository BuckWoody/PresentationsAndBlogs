# Workshop: Shut The Front Door

#### <i>A Security Course from Buck Woody and David Seis</i>

<p style="border-bottom: 1px solid lightgrey;"></p>

<img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/textbubble.png"> <h2>Module 01: Common Security Breaches</h2>

In this module of the workshop you'll cover the main avenues attackers use to compromise a user's system.

In each module you'll get more references, which you should follow up on to learn more. Also watch for links within the text - click on each one to explore that topic.

You'll cover these topics in the workshop:

<dl>
  <dt><a href="#UserError" target="_blank">1.1 - User Error
  <dt><a href="#VulnerableSystems" target="_blank">1.2 - Vulnerable Systems
  <dt><a href="#Credentials" target="_blank">1.3 - Loss of Credentials
</dl>

<p style="border-bottom: 1px solid lightgrey;"></p>

<h2 id="UserError"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">1.1 User Error</h2>

<p>Studies show that Cybercrime has <a href="https://purplesec.us/resources/cyber-security-statistics/" target="_blank">increased by over 600%</a> since 2019. More security vectors, users not applying updates, weak passwords, falling prey to phishing (clicking links and opening files), downloading bad software, and sharing sharing suspicious links are all causes of increased attack surfaces on the user's systems. Most users are not technically savvy enough to recognize when they are being attacked. No matter how much you secure a system, users clicking a spurious link can allow an attacker into the computer, so the first line of defense for your environment is to brief the user so that they understand how attackers work, and what they can do to prevent attacks.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/point1.png"><b>Activity: Internet Scamming - User Awareness and Education</b></p>

<p>In this activity you will view a video on the process scammers follow to attack a victim. You can use the information in the videos to create a briefing for your users.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Task</b></p>
<br>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">Choose one of the following videos to review:</p>

- <a href="https://www.youtube.com/watch?v=pImi-MKMyJs&ab_channel=Kitboga">KitBoga -  scamming/phishing awareness</a>
- <a href="https://www.youtube.com/watch?v=le71yVPh4uk&list=PLBNmQJqxpaMaxqghShRiOnHUjO00ZCsor&ab_channel=JimBrowning">Jim Browning - Phone and internet scamming awareness</a>
- <a href="https://www.youtube.com/watch?v=R12_y2BhKbE&ab_channel=GoogleforEducation">Google - Education for phishing and scams</a>
- <a href="https://www.youtube.com/watch?v=sdpxddDzXfE&ab_channel=NOVAPBSOfficial">NOVA PBS - Cybersecurity 101</a>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">From your review, note any pertinent facts you wish to explain to the user.</p>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<br>
<h2 id="VulnerableSystems"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">1.2 Vulnerable Systems</h2>

All systems connected to a network can be a target for an attack. Many systems come with default configurations, and many of those are not set for the highest level of security. Your next step is to evaluate these configurations along with the users. One of the most common configuration settings that should be changed on a new system or software installation is to ensure any default passwords are changed to one that meets <a href="https://pages.nist.gov/800-63-4/sp800-63b.html">current NIST password guidance (SP 800-63B-4, finalized July 2025).</a> That revision favors length over forced complexity: long, unique passphrases (ideally 15+ characters, with systems supporting at least 64), no more mandatory periodic changes, and no more secret questions ("knowledge-based authentication") as a verifier.

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/point1.png"><b>Activity: Finding Default Passwords.</b></p>
You will identify a few key internet connected devices in every home and business and do some security research for each.

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>

Take an inventory of your router and any other network connected devices that such as cameras, fire alarms, door locks, and medical sensors. 

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Identify the brand and model used for each device that has a password. Search for the <a href="https://en.wikipedia.org/wiki/Default_password">default password</a> on that device using <a href="https://cirt.net/passwords">Cirt.net</a>'s default password database. If the website doesnt have the brand, use a search engine to find the default credentials.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Change the password to a long, unique passphrase <a href="https://support.microsoft.com/en-us/windows/create-and-use-strong-passwords-c5cebb49-8c53-4f5e-2bc4-fe357ca048eb">using the tips you find here</a>. If your organization allows it, you can also <a href="https://cybernews.com/password-generator/">use a password generator</a> and storage tool <a href="https://nordpass.com/">such as NordPass</a>. An even stronger solution is <a href="https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf">phishing-resistant Multi-Factor Authentication (CISA)</a> — a FIDO2/WebAuthn security key or passkey — wherever the device or service supports it, rather than SMS or app-based codes alone.</p>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<br>
<h2 id="Credentials"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">1.3 Loss of Credentials</h2>

<p>Another common vulnerability is when a company or device at a business has been comprimised. When a company is hacked one of the prime targets is the personal information of the customers and internal users. These credentials are then used to perform illegal activities or compromise other systems.</p>

<p>Companies and organizations can help prevent these lossses, but should also notify all affected users and customers that the breach occurred, along with specific steps they can take to secure their own systems. <a href="https://us-cert.cisa.gov/incident-notification-guidelines">Your organization should develop and explain a formal incident response to alert users to the issue and give them a checklist to follow to secure their system</a>.</p>  

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/point1.png"><b>Activity: Have you been Pwned?</b></p>
You will use a website that catalogues the credentials lost in large data breaches and posted on dark web boards for others to use. 
<br>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>
<br>

<p>Go to <a href="https://haveibeenpwned.com/" target="_blank">Have I been Pwned?</a> and type in your e-mail addresses. This website will tell you if your credentials have been compromised and where they were leaked from.</p>

>NOTE: This tool does not have your password, nor will it ask for one. It checks a database of known breaches for your e-mail account.

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Go to <a href="https://haveibeenpwned.com/" target="_blank">Have I been Pwned?</a></p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Identify any email addresses you would like to check and enter them into the tool.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Look at the results - if your credentials have been comprimised, change the password for that location. If the password and email combination is used in multiple places, you should change those as well. Unique passwords are important in preventing an attacker from gaining even more ground after a breach.</p>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/owl.png"><b>For Further Study</b></p>

<br>
<ul>
    <li><a href="https://www.cisa.gov/" target="_blank">Cybersecurity & Infrastructure Security Agency (Articles on most national cybersecurity incidents.) </a></li>
    <li><a href="https://haveibeenpwned.com/" target="_blank">Have I been pwned? A website that catalogs data breaches and provides a service to see if your email or phone (and connected password) has been leaked, and from where.</a></li>
    <li><a href="https://purplesec.us/resources/cyber-security-statistics/" target="_blank">PurpleSec.us: A website that collects data to identify trends in cybersecuirty</a></li>
    <li><a href="https://pages.nist.gov/800-63-4/sp800-63b.html">NIST Digital Identity Guidelines, SP 800-63B-4</a></li>
    <li><a href="https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf" target="_blank">CISA: Implementing Phishing-Resistant MFA</a></li>
</ul>

<br>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/geopin.png"><b >Next Steps</b></p>

Next, Continue to <a href="Module02.md" target="_blank"><i> Module 02: Basic Security Tools</i></a>.
  
