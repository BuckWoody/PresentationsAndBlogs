# Workshop: Shut The Front Door

#### <i>A Security Course from Buck Woody and David Seis</i>

<p style="border-bottom: 1px solid lightgrey;"></p>

<img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/textbubble.png"> <h2>Module 04: Securing the Data Layer</h2>

The modules so far covered the "edge" of your environment — the user and their workstation. But the reason attackers go to all that trouble is almost always the same: the data. Once an attacker is past the edge, the database is usually where they are headed, because that's where the customer records, credentials, financial data, and trade secrets live. This module covers hardening the two database platforms most of you will run into: Microsoft SQL Server (including Azure SQL) and PostgreSQL.

In each module you'll get more references, which you should follow up on to learn more. Also watch for links within the text - click on each one to explore that topic.

You'll cover these topics in this Module of the workshop:
<dl>
  <dt><a href="#WhyData" target="_blank">4.1 - Why the Data Layer Is the Real Target</a></dt>
  <dt><a href="#SQLServer" target="_blank">4.2 - Securing Microsoft SQL Server and Azure SQL</a></dt>
  <dt><a href="#Postgres" target="_blank">4.3 - Securing PostgreSQL</a></dt>
  <dt><a href="#SharedPrinciples" target="_blank">4.4 - Shared Principles Across Both Platforms</a></dt>
</dl>

<p style="border-bottom: 1px solid lightgrey;"></p>

<h2 id="WhyData"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">4.1 Why the Data Layer Is the Real Target</h2>

<p>Everything in Modules 01-03 — phishing, weak or default passwords, unpatched systems, stolen credentials — are the *avenues* attackers use. The database is frequently the *destination*. A compromised laptop is a foothold; a compromised database is the payoff, because it concentrates value in one place. Most data layer breaches trace back to the same handful of root causes: a database left reachable from the internet with weak or default credentials, a SQL injection flaw in an application, over-privileged accounts (service accounts or users with far more access than their job requires), unencrypted data at rest or in transit, and missed patches on the database engine itself.</p>

<p>The good news is that the database security practices below are a direct extension of what you already covered: strong, unique credentials and MFA (Module 01), keeping systems patched (Module 02), and a zero-trust, least-privilege mindset (Module 03) — applied specifically to the data tier.</p>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<h2 id="SQLServer"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">4.2 Securing Microsoft SQL Server and Azure SQL</h2>

<p>Microsoft publishes detailed, regularly updated guidance for securing SQL Server and Azure SQL. Rather than duplicate it, this section summarizes the priorities and links you to the authoritative source for each.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/point1.png"><b>Activity: Walk through the SQL Server security checklist</b></p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>
<p>In this activity you will review the core hardening areas for SQL Server and Azure SQL, and compare them against a real (or sample) instance.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Isolate and harden the server first.</b> Install databases in the secure zone of the corporate intranet, never connect an instance directly to the internet, put a firewall between the server and the internet, and don't install SQL Server on a domain controller. See <a href="https://learn.microsoft.com/en-us/sql/sql-server/install/security-considerations-for-a-sql-server-installation" target="_blank">Security considerations for a SQL Server installation (Microsoft Learn)</a>.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Use strong authentication, and stop relying on the <code>sa</code> account.</b> Require Windows Authentication where possible, use Kerberos, and if SQL Authentication is required, assign the <code>sa</code> account a strong, unique password and consider disabling it in favor of named logins. On SQL Server 2022 and Azure SQL, prefer <a href="https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-overview" target="_blank">Microsoft Entra authentication</a> (formerly Azure AD) over SQL logins — it centralizes identity, supports MFA and Conditional Access, and lets you eliminate passwords from connection strings entirely via <a href="https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-azure-ad-only-authentication" target="_blank">Microsoft Entra-only authentication</a>.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Run services with least privilege.</b> Associate the SQL Server and SQL Server Agent services with low-privileged accounts (ideally <a href="https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/group-managed-service-accounts-overview" target="_blank">group managed service accounts (gMSA)</a>), not a high-privilege domain account.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Prevent SQL injection at the code level.</b> This is still one of the most common ways attackers reach the data layer. Always build dynamic SQL with parameters, never by concatenating user input; review any code that calls <code>EXECUTE</code>, <code>EXEC</code>, or <code>sp_executesql</code>; and avoid <code>xp_cmdshell</code> entirely. See <a href="https://learn.microsoft.com/en-us/sql/relational-databases/security/sql-injection" target="_blank">SQL injection (Microsoft Learn)</a> and the <a href="https://learn.microsoft.com/en-us/sql/relational-databases/security/sql-server-security-best-practices" target="_blank">SQL Server security best practices</a> guide.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Encrypt data at rest and in use.</b> Enable <a href="https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption" target="_blank">Transparent Data Encryption (TDE)</a> so database, backup, and tempdb files are encrypted on disk (this is on by default for new Azure SQL databases). For the most sensitive columns (SSNs, financial account numbers, health data), use <a href="https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine" target="_blank">Always Encrypted</a> — preferring randomized over deterministic encryption — so that even DBAs and privileged users can't see plaintext values without a client holding the key.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Apply least-privilege access inside the database, not just at the server.</b> Grant column-level <code>SELECT</code>/<code>REFERENCES</code>/<code>UPDATE</code> permissions instead of blanket table access where you can. Layer in <a href="https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security" target="_blank">Row-Level Security (RLS)</a> so users only see rows relevant to them, and <a href="https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking" target="_blank">Dynamic Data Masking (DDM)</a> to obscure sensitive values in query results for non-privileged users when encryption isn't an option. Remember DDM does **not** stop a privileged account (<code>db_owner</code>, <code>sysadmin</code>) from seeing real values, and doesn't stop inference/brute-force queries by itself — combine it with real access control.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Turn on detection, not just prevention.</b> Enable <a href="https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-sql-introduction" target="_blank">Microsoft Defender for SQL</a> for vulnerability assessment and anomaly/threat detection across on-premises, VM-hosted, and Azure SQL instances.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Treat backup restores as a high-risk operation.</b> Never restore a backup from an untrusted source — a malicious backup file is a known vector for compromising a healthy server. Keep a regular, separately-secured full backup schedule so a compromised admin account can't delete your recovery path. See <a href="https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/security-considerations-best-practices#security-risk-of-restoring-backups-from-untrusted-sources" target="_blank">security risk of restoring backups from untrusted sources</a>.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Patch the engine and the host.</b> Ransomware against SQL Server overwhelmingly arrives through compromised RDP/SSH or an unpatched OS, not a database-engine zero-day — so Windows Update (Module 02) and database patching are the same discipline applied twice. See <a href="https://learn.microsoft.com/en-us/security/ransomware/human-operated-ransomware" target="_blank">human-operated ransomware guidance (Microsoft)</a>.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/owl.png"><b>Authoritative SQL Server and Azure SQL references</b></p>
<ul>
    <li><a href="https://learn.microsoft.com/en-us/sql/relational-databases/security/sql-server-security-best-practices" target="_blank">SQL Server security best practices (Microsoft Learn)</a> — the primary, continuously updated source for this section.</li>
    <li><a href="https://learn.microsoft.com/en-us/sql/relational-databases/security/securing-sql-server" target="_blank">Securing SQL Server (Microsoft Learn)</a></li>
    <li><a href="https://learn.microsoft.com/en-us/sql/relational-databases/security/sql-server-encryption" target="_blank">SQL Server Encryption overview (Microsoft Learn)</a></li>
    <li><a href="https://learn.microsoft.com/en-us/azure/azure-sql/database/security-overview" target="_blank">Azure SQL Database and SQL Managed Instance security capabilities overview (Microsoft Learn)</a></li>
    <li><a href="https://learn.microsoft.com/en-us/azure/azure-sql/database/security-best-practice" target="_blank">Playbook for addressing common security requirements with Azure SQL (Microsoft Learn)</a></li>
    <li><a href="https://www.cisecurity.org/benchmark/microsoft_sql_server" target="_blank">CIS Microsoft SQL Server Benchmark</a> — free, vendor-neutral, numbered hardening checklist covering SQL Server 2019, 2022, and 2025.</li>
</ul>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<h2 id="Postgres"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">4.3 Securing PostgreSQL</h2>

<p>PostgreSQL has no single vendor, so "official" guidance is split between the PostgreSQL Global Development Group's own documentation and benchmarks published by the Center for Internet Security (CIS) with input from major PostgreSQL vendors (Crunchy Data, EnterpriseDB, Percona). Both are referenced below.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/point1.png"><b>Activity: Review your PostgreSQL authentication and access configuration</b></p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>
<p>In this activity you will review the areas of a PostgreSQL deployment most commonly left misconfigured.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Lock down <code>pg_hba.conf</code>.</b> This file controls who can connect, from where, and with what authentication method, and entries are evaluated top to bottom — a broad, permissive rule placed early can silently override a stricter one below it. Avoid the <code>trust</code> method on any network-reachable connection (it authenticates with no password check at all), and avoid plain <code>password</code> over an unencrypted link. Use <code>scram-sha-256</code> for password authentication. See the <a href="https://www.postgresql.org/docs/current/auth-pg-hba-conf.html" target="_blank">Client Authentication / pg_hba.conf chapter (PostgreSQL official docs)</a> and <a href="https://www.postgresql.org/docs/current/auth-methods.html" target="_blank">authentication methods</a>.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Require and verify TLS.</b> PostgreSQL supports encrypting client/server traffic, but by default the client does not verify the server's certificate. In any security-sensitive environment, set <code>sslmode=verify-full</code> on the client so you're protected against both eavesdropping and man-in-the-middle connections, not just passive sniffing. See <a href="https://www.postgresql.org/docs/current/ssl-tcp.html" target="_blank">Secure TCP/IP Connections with SSL (PostgreSQL official docs)</a>.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Apply least privilege through roles.</b> Don't let applications connect as a superuser. Create role-per-application (or per-service) accounts with only the privileges they need, and use <code>GRANT</code>/<code>REVOKE</code> deliberately rather than relying on default public schema privileges.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Use Row-Level Security (RLS) for multi-tenant or fine-grained access.</b> RLS lets you restrict which rows a role can see or modify, declaratively and transparently, enforced inside the database no matter how the query arrives — similar in purpose to SQL Server's RLS. Remember the table owner and roles with the <code>BYPASSRLS</code> attribute bypass these policies by default.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Prevent SQL injection the same way you would anywhere else.</b> Always use parameterized queries / prepared statements from application code; never build SQL by string concatenation with user input. This is a code-layer discipline, not a database setting, but it's the single most common way attackers reach a PostgreSQL instance.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Encrypt sensitive data, and know what encryption doesn't cover.</b> Passwords are stored as salted hashes (not reversible) when using <code>scram-sha-256</code>; MD5 password hashing is deprecated and being removed, so migrate off it. For encryption at rest, PostgreSQL itself relies on the filesystem/disk or your cloud provider's encryption (e.g., Azure Database for PostgreSQL and Amazon RDS both encrypt storage by default); for column-level, application-transparent encryption, evaluate the <code>pgcrypto</code> extension.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Turn on auditing.</b> Core PostgreSQL logging is off by default for most activity. Install and enable the <a href="https://github.com/pgaudit/pgaudit" target="_blank">pgAudit</a> extension for detailed, compliance-grade session and object audit logging, in addition to basic connection logging.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Patch on a schedule.</b> The PostgreSQL project ships minor releases with security fixes roughly quarterly, and major versions have a defined support window — check your version against the <a href="https://www.postgresql.org/support/versioning/" target="_blank">versioning policy</a> so you aren't running an unsupported major version with no security fixes at all.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/owl.png"><b>Authoritative PostgreSQL references</b></p>
<ul>
    <li><a href="https://www.postgresql.org/docs/current/auth-pg-hba-conf.html" target="_blank">PostgreSQL official docs: The pg_hba.conf File</a></li>
    <li><a href="https://www.postgresql.org/docs/current/auth-methods.html" target="_blank">PostgreSQL official docs: Authentication Methods</a></li>
    <li><a href="https://www.postgresql.org/docs/current/ssl-tcp.html" target="_blank">PostgreSQL official docs: Secure TCP/IP Connections with SSL</a></li>
    <li><a href="https://www.postgresql.org/docs/current/encryption-options.html" target="_blank">PostgreSQL official docs: Encryption Options</a></li>
    <li><a href="https://www.postgresql.org/docs/current/ddl-rowsecurity.html" target="_blank">PostgreSQL official docs: Row Security Policies</a></li>
    <li><a href="https://www.postgresql.org/support/security/" target="_blank">PostgreSQL official security advisories and supported-version policy</a></li>
    <li><a href="https://www.cisecurity.org/benchmark/postgresql" target="_blank">CIS PostgreSQL Benchmark</a> — free, numbered hardening checklist, currently covering PostgreSQL 16-18.</li>
    <li><a href="https://www.crunchydata.com/blog/using-the-cis-postgresql-benchmark-to-enhance-your-security" target="_blank">Crunchy Data: Using the CIS PostgreSQL Benchmark to Enhance Your Security</a></li>
    <li><a href="https://www.enterprisedb.com/blog/how-to-secure-postgresql-security-hardening-best-practices-checklist-tips-encryption-authentication-vulnerabilities" target="_blank">EnterpriseDB: PostgreSQL Security Hardening Best Practices</a></li>
    <li><a href="https://www.percona.com/blog/postgresql-database-security-best-practices/" target="_blank">Percona: PostgreSQL Database Security Best Practices</a></li>
</ul>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<h2 id="SharedPrinciples"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">4.4 Shared Principles Across Both Platforms</h2>

<p>Notice that the SQL Server and PostgreSQL checklists above are nearly the same list, just with different product names. That's the point: database security is mostly the fundamentals from Modules 01-03, applied again at the data tier:</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Strong, unique, MFA-backed credentials for every human and service account — no shared logins, no default passwords.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Least privilege everywhere: service accounts, application accounts, and human DBAs should each hold only the access their role requires.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Encrypt data at rest and in transit by default; encrypt the most sensitive columns end-to-end.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Never trust application input — parameterized queries are non-negotiable.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Patch on a schedule, for both the database engine and the underlying OS.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Log and audit access to sensitive data, and actually review those logs.</p>
<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  Treat backups as both an asset to protect and a risk to validate before restoring.</p>

<p>You'll use this same list again, formatted as an auditable checklist, at the end of the course. The Security Audit Checklist's new "Data Layer Security" section (07) distills everything above into items you can walk through on a live system.</p>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/geopin.png"><b >Next Steps</b></p>

Next, Continue to <a href="Module05.md" target="_blank"><i> Module 05: Securing Against AI Agentic Attacks</i></a>.
