#  Joining the Windows 11 Client to the Domain

## Overview

Configured networking on both machines and joined the Windows 11 client to the Houtech.local domain, then verified the join by signing in with a domain account.

## Objectives


- Confirm and configure the domain controller's network settings for reliable client discovery
- Assign a static IP and matching DNS configuration on both the server and client
- Join the Windows 11 client to the Houtech.local domain
- Verify the join at both the client and domain controller
- Confirm domain authentication works end-to-end with a real domain user account


## Process

1. Opening an Elevated Command Prompt

Opened the Run dialog on Server 19, typed cmd, and launched it with administrative privileges to run network diagnostics and configuration commands.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20071357.png?raw=true)

2. Checking the Domain Controller's Network Configuration

Ran ipconfig on the domain controller to check its existing IP address, subnet mask, and default gateway.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20071418.png?raw=true)

3. Opening TCP/IPv4 Settings

Opened the network adapter's Ethernet Properties from Control Panel and selected Internet Protocol Version 4 (TCP/IPv4) to reach the settings for a static IP and DNS server.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20071604.png?raw=true)

4. Setting a Static IP and Self-Referencing DNS on the DC

Set the domain controller's IP to 10.0.2.15, subnet mask 255.255.255.0, default gateway 10.0.2.2, and pointed the preferred DNS server back at itself (10.0.2.15) so it could host the Houtech.local DNS zone.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20085020.png?raw=true
)

5. Setting a Static IP and DNS on the Windows 11 Client

Assigned the client a static IP of 10.0.2.20 on the same subnet, with its preferred DNS server set to 10.0.2.15 (the domain controller).

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-07-01%20095919.png?raw=true)

6. Opening System Properties on the Client

Opened an elevated command prompt on the Windows 11 client and ran sysdm.cpl to jump directly to the System Properties window and the Computer Name tab.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20080256.png?raw=true)

7. Selecting Domain and Entering the Domain Name

Clicked "Change" on the Computer Name tab, selected the Domain radio button, and entered Houtech.local as the domain to join.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20080324.png?raw=true)

8. Confirming the Domain Name

Double-checked that the domain field correctly read houtech.local before submitting, to avoid a failed join from an FQDN typo.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20083149.png?raw=true)

9. Entering Credentials to Authorize the Join

Responded to the Windows Security prompt requesting the name and password of an account with permission to join the domain.
![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20083237.png?raw=true)
10. Authenticating as the Domain Administrator

Entered HOUTECH300\Administrator with the corresponding password to authorize creation of the new computer object in Active Directory.
![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20083953.png?raw=true)
11. Confirming a Successful Domain Join

Received the message "Welcome to the Houtech.local domain" after Windows processed the request.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20084036.png?raw=true)

12. Verifying the New Computer Object in Active Directory

Opened Active Directory Users and Computers on the domain controller, browsed to the default Computers container, and confirmed a new computer object named WINDOWS11 had appeared.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20084728.png?raw=true
)
13. Reviewing Existing Domain User Accounts

Expanded the Department OU and opened the Human Resources OU to review existing domain user accounts and the department's security group ahead of a sign-in test.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20090301.png?raw=true
)
14. Signing In to the Client with a Domain Account

Restarted the Windows 11 client, selected "Other user," and signed in with the domain account dsmith, with the sign-in target correctly showing HOUTECH300.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20090349.png?raw=true)

15. Confirming Successful Domain Authentication

Checked the Start menu and confirmed the signed-in account as David Smith (dsmith@Houtech.local) — proof the client authenticated against Active Directory rather than a local account.

![image alt](https://github.com/Hamedadams01/Join-Domain/blob/main/Screenshot%202026-06-22%20090933.png?raw=true)
