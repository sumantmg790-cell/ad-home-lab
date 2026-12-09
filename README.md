<div align="center">
Active Directory Home Lab
A small Windows domain I built from scratch to get hands-on with everyday IT support work
![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D4?logo=windows&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows-11%20Enterprise-0078D4?logo=windows11&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-lab-183A61?logo=virtualbox&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)
</div>
---
About this lab
I wanted to practise the things I do on a service desk, like resetting passwords, changing group access, closing off accounts, and working out why a policy isn't applying. So I built my own domain in VirtualBox and used it as a sandbox.
> [!NOTE]
> Every name, user and password here is made up for the lab. There's no real company or personal data in this repo.
	
Domain	`lab.local` (NetBIOS name `LAB`)
Server	DC01, Windows Server 2022 Standard Evaluation
Client	CLIENT01, Windows 11 Enterprise Evaluation
Hypervisor	VirtualBox
Layout
```mermaid
flowchart LR
    NET([Internet]) --- NAT[NAT adapter]
    NAT --- DC
    subgraph LAB["Internal network: labnet (192.168.10.0/24)"]
        DC["DC01<br/>192.168.10.10<br/>AD DS, DNS, DHCP"]
        CL["CLIENT01<br/>DHCP: 192.168.10.100 to .200<br/>Windows 11 Enterprise"]
        DC <--> CL
    end
```
DC01 has two network adapters. One sits on the internal `labnet` network with a static IP of `192.168.10.10`, and the other is a NAT adapter so the server can get online for activation. CLIENT01 only has the lab adapter and gets its address from DC01's DHCP scope.
What's in the lab
A domain controller running Active Directory and DNS
DHCP with a scope of 192.168.10.100 to 192.168.10.200
Four OUs: Staff, IT, Admin and Disabled Users
Three groups: All-Staff, IT-Staff and Admin-Staff
Five test users spread across the OUs
A Windows 11 client joined to the domain
A Group Policy that blocks Control Panel for the Staff OU
<details>
<summary><b>The order I built it in</b></summary>
<br>
Installed Windows Server on DC01, gave it a static IP on the lab adapter, pointed its DNS at itself and renamed it.
Installed AD DS and created `lab.local` with `Install-ADDSForest`.
Installed DHCP, authorised it in AD and set up the scope, DNS server and domain name options.
Created the OUs, groups and test users in PowerShell, then added the users to their groups.
Built CLIENT01 on the same internal network, checked it picked up a lease and the right DNS, joined it to the domain and signed in as a domain user.
Made a Group Policy for the Staff OU and checked it landed on the client.
I took a VirtualBox snapshot after each big step so I could roll back if something broke.
</details>
---
Screenshots
Building the server
<table>
  <tr>
    <td width="50%" valign="top">
      <img src="Screenshots/01-installing-windows-server-on-dc01.png" alt="Windows Server setup on DC01">
      <br><sub><b>01. Server setup.</b> Choosing the Administrator password at the end of the Windows Server install.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="Screenshots/02-dc01-first-boot.png" alt="DC01 first boot">
      <br><sub><b>02. First boot.</b> DC01 is up and waiting at the lock screen.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="Screenshots/03-dc01-static-ip-and-hostname.png" alt="DC01 ipconfig and hostname">
      <br><sub><b>03. DC01 network.</b> Static address on the lab adapter, NAT adapter for internet, hostname DC01.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="Screenshots/04-dhcp-scope.png" alt="DHCP scope">
      <br><sub><b>04. DHCP scope.</b> Active, 192.168.10.100 to 192.168.10.200.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="Screenshots/05-dhcp-options-and-service.png" alt="DHCP options and service status">
      <br><sub><b>05. DHCP options.</b> DNS server and domain name handed out to clients, service running.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="Screenshots/06-users-and-group-membership.png" alt="Users and group membership">
      <br><sub><b>06. Users and groups.</b> Five enabled test users and who's in which group.</sub>
    </td>
  </tr>
</table>
Client, domain and policy
<table>
  <tr>
    <td width="50%" valign="top">
      <img src="Screenshots/07-client-dhcp-and-dns.png" alt="Client ipconfig and nslookup">
      <br><sub><b>07. CLIENT01.</b> Lease from DHCP, DNS from DC01. It also shows a DNS problem I had to fix, covered below.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="Screenshots/08-client-signed-in-as-domain-user.png" alt="Signed in as a domain user">
      <br><sub><b>08. Domain sign-in.</b> Signed in as <code>tuser1@lab.local</code>.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="Screenshots/09-group-policy-control-panel-blocked.png" alt="Control Panel blocked by Group Policy">
      <br><sub><b>09. Group Policy.</b> A Staff user gets blocked from opening Control Panel.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="Screenshots/10-group-change-and-offboarding.png" alt="Group change and offboarding">
      <br><sub><b>10. Helpdesk tasks.</b> Moving a user to another group and offboarding a leaver.</sub>
    </td>
  </tr>
</table>
---
Helpdesk tasks I tried
Password reset with `Set-ADAccountPassword`
Changing groups: moved a user from All-Staff to IT-Staff and checked the membership
Offboarding: disabled a leaver's account and moved it to the Disabled Users OU
Policy check: made sure a Group Policy setting actually reached a domain user on the client
```powershell
# Reset a password
Set-ADAccountPassword -Identity tuser1 -Reset -NewPassword (Read-Host -AsSecureString "New password")

# Move a user between groups
Remove-ADGroupMember -Identity "All-Staff" -Members tuser1 -Confirm:$false
Add-ADGroupMember -Identity "IT-Staff" -Members tuser1

# Offboard a leaver
Disable-ADAccount -Identity tuser5
Get-ADUser tuser5 | Move-ADObject -TargetPath "OU=Disabled Users,DC=lab,DC=local"
```
---
Things that went wrong
Plenty didn't work first time. Here's what happened and what fixed it.
<details>
<summary><b>New users kept getting rejected</b></summary>
<br>
`New-ADUser` threw "The password does not meet the length, complexity, or history requirement of the domain" on every user.
<img src="Screenshots/11-problem-password-policy.png" alt="Password policy error" width="80%">
The password I'd typed wasn't strong enough for the default domain policy. The prompt hides what you type, so I couldn't tell if I'd also mistyped it, and the policy rejects passwords that include part of the account name too. A longer password with upper and lower case, a number and a symbol sorted it out.
When I ran the commands again, some of the accounts already existed, so I got "account already exists" errors. Now I check with `Get-ADUser` before running the create commands a second time.
</details>
<details>
<summary><b>Couldn't enable tuser2</b></summary>
<br>
`Enable-ADAccount` gave the same complexity error for `tuser2`.
<img src="Screenshots/12-problem-password-not-set.png" alt="Enable account error" width="80%">
I'd reset the password for `tuser1` but never for `tuser2`, and an account without a valid password can't be enabled. Setting the password first and then enabling the account worked, and I used a loop for the rest:
```powershell
foreach ($u in "tuser2","tuser3","tuser4","tuser5") {
    Set-ADAccountPassword -Identity $u -Reset -NewPassword $pw
    Enable-ADAccount -Identity $u
}
```
</details>
<details>
<summary><b>The client was told about an address it couldn't reach</b></summary>
<br>
Running `nslookup lab.local` on CLIENT01 came back with `10.0.2.15` as well as `192.168.10.10` (you can see it in screenshot 07 above).
That's DC01's NAT adapter registering itself in DNS. The client has no route to it, and that kind of thing can cause slow or failed logons. I turned off DNS registration on that adapter, restarted Netlogon, re-registered DNS, and deleted the `10.0.2.15` host records in DNS Manager:
```powershell
Set-DnsClient -InterfaceAlias "Ethernet 2" -RegisterThisConnectionsAddress $false
Restart-Service Netlogon
ipconfig /registerdns
```
</details>
<details>
<summary><b>Joining the domain took a few goes</b></summary>
<br>
`Add-Computer` first failed with "The user name or password is incorrect." Then I made a couple of typos in the command (a comma in the domain name and a space after a hyphen), then got an error because `-NewName` matched the PC's current name, and finally a message that the computer was already in the domain.
So it went credentials problem, then typos, then a join that had actually worked but hadn't restarted yet. I reset the domain Administrator password on DC01 so I knew what it was, used `Get-Credential` for the login box, dropped `-NewName`, restarted the client, and signed in as `LAB\tuser1` to confirm.
Lesson from that one: read the error properly, paste commands instead of retyping them, and remember a failed command can still leave things half done.
</details>
---
What I took away
DNS has to be right before anything else in a domain works, and a second network adapter on a domain controller can cause some confusing results.
Hidden password prompts make it easy to slip up, so I check with `Get-ADUser` after each step.
Snapshots make it a lot less scary to try things.
PowerShell errors usually tell you what's wrong if you slow down and read them.
What this lab doesn't cover
It's one domain controller and one client, so it's a learning setup, not anything production-ready. It runs on Microsoft evaluation software, which is why the client shows a licence watermark in some screenshots, and there's no router on the lab network, so the client has no internet.
Next
[ ] PowerShell scripts to onboard and offboard users from a CSV file
[ ] An account lockout policy, then practise unlocking accounts
[ ] A second Group Policy tested against a different OU
---
<div align="center">
Built by Suman Tamang · IT Support · Hobart, TAS
LinkedIn
</div>
