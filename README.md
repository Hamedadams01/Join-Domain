## Join-Domain
# Overview
This project covers joining the Windows 11 client to the Houtech.local domain — from configuring static IPs on both the domain controller and client, through the actual domain join process, to verifying a domain account could successfully sign in.
# Objectives

- Verify and configure network settings on the domain controller so it can reliably serve DNS
- Assign a static IP and matching DNS server to the Windows 11 client
- Join the Windows 11 client to the Houtech.local domain
- Verify the join succeeded both on the client and in Active Directory
- Confirm a domain user account could authenticate on the joined client

# Step-by-Step

- I opened an elevated Command Prompt on Server 19 via the Run dialog so I could run diagnostics and configuration commands before joining any clients.
- I ran ipconfig on the domain controller to check its existing IP address, subnet mask, and default gateway.
- I opened the network adapter's Ethernet Properties and selected Internet Protocol Version 4 (TCP/IPv4) to reach the settings for a static IP and DNS server.
- I set the domain controller's IP to 10.0.2.15, subnet mask 255.255.255.0, gateway 10.0.2.2, and pointed its preferred DNS server back at itself (10.0.2.15) so it could host the Houtech.local DNS zone.
- I opened the same TCP/IPv4 Properties on the Windows 11 client and assigned it a static IP of 10.0.2.20 on the same subnet, with its preferred DNS server set to 10.0.2.15 (the domain controller).
- I opened an elevated command prompt on the client and ran sysdm.cpl to jump directly to System Properties.
- I clicked "Change" on the Computer Name tab, selected "Domain," and typed Houtech.local as the domain to join.
- I double-checked the domain field read "houtech.local" correctly before clicking OK, to avoid a failed join from a typo.
- I entered HOUTECH300\Administrator and the corresponding password at the Windows Security credentials prompt.
- I clicked OK and received the "Welcome to the Houtech.local domain" confirmation message.
- I opened Active Directory Users and Computers on the domain controller and confirmed a new computer object named WINDOWS11 appeared in the default Computers container.
- I expanded the Department OU and opened Human Resources in ADUC to review existing domain user accounts before choosing one to test sign-in with.
- I restarted the Windows 11 client, selected "Other user," and signed in with the domain account dsmith, confirming the sign-in target read "HOUTECH300."
- I checked the Start menu after signing in and confirmed the account showed as David Smith, dsmith@Houtech.local, verifying the domain authentication worked end-to-end.

# Conclusion

- The Windows 11 client was successfully joined to the Houtech.local domain
- A new computer object (WINDOWS11) was created and verified in Active Directory
- A domain user account (dsmith) successfully authenticated on the client, confirming the trust relationship works
- The client is now ready to receive domain-based policies, permissions, and resources
