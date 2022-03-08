Provisioning the roles and the associations of a user based on an attribute in his object is widely regarded as an extremely useful practice. Larger organizations often have many active applications such as PowerDNS-Admin. Therefore, the need arises for there to be a central management mechanism that monitors every application available. 

Such mechanism, in its complete form, is tailored for projects/applications like PowerDNS-Admin, as it provides an automated and mistake proof flow that can be reiterated across multiple Authentication Providers that PDA already utilizes. 

While fragments of auto provisioning, especially regarding roles, were already here and there in PDA, the methods were either **protocol specific** (e.g. the _LDAP group membership_), **not completed** (e.g. the _OIDC Account autoprovisioning_, which focused on User-Account associations & Account auto-creations), or **Administrator-oriented** (e.g. the _SAML attribute_ used to get admin status from). Thus, we introduced the encoding of all privileges in a URN syntax value, that all authentication services can convey via a corresponding **attribute**. 

Auto provisioning makes use of an attribute located in the User's object. In general, specifics about this attribute like its _title_ or its _semantic_ within the context of a project (or within the context of an Authentication Provider) are left up to the project manager's discretion. The only limitation is that it should only consist of **Directory or ASCII type Strings**. There is a wide range of attributes that fulfil this criterion amongst different Protocols, however a good example is [eduPersonEntitlement](https://www.switch.ch/aai/support/documents/attributes/edupersonentitlement/).

The allowed syntax for records inside the attribute of the user's object is:

```text.
if PDA-Role∈[Administrator, Operator]:
    syntax:=prefix:"powerdns-admin":PDA-Role
else:
    syntax:=prefix:"powerdns-admin":PDA-Role:<domain>:<account>

where prefix is given by an admin of PDA in the configurable field "ADVANCE:Urn prefix".
```
**WARNING!** The *prefix* must follow the Context-free Grammar stated in RFC no.[8141](https://datatracker.ietf.org/doc/html/rfc8141).

Some examples complying with the syntax above are:
> **urn:mace:organization.com:powerdns-admin:Administrator**  _(to set user as a **Administrator**.)_  
> **urn:mace:organization.com:powerdns-admin:User:example.com**  _(to give user access to domain **example.com**.)_  
> **urn:mace:organization.com:powerdns-admin:User:example.com:examplenet**  _(to give user access to domain **example.com** and add them to account **example.net**.)_  
> **urn:mace:organization.com:powerdns-admin:User::examplenet**  _(to add user to account **example.net**.)_


Note: To use Roles&Associations Provisioning in its fullest potential, the **domains and accounts** provided in the entries **must already exist**, or else entries with no match in the local dB will be skipped.

To keep users' privileges in-sync between the PDA's database and the LDAP, OIDC or SAML, when no valid "powerdns-admin" values are found for the logged-in user, PDA will purge all privileges from the local database for this user. To avoid unintentional wipe outs of existing PDA privileges especially when admins enable this feature for the first time, the option ***"Purge Roles if empty"*** is also available. 

If toggled **on**, LDAP/OIDC/SAML entries that have no valid "powerdns-admin" records to their object's attribute, will **lose all their associations** with any domain or account, also reverting to a PDA-User in the process, despite their current role in the local db. If toggled **off**, in the same scenario they get to **keep their existing associations** and their current PDA-Role. 

### Handling Multiple Attributes

PowerDNS-Admin Autoprovisioning follows an additive policy regarding User's **Associations with Domains and Accounts**. At the end of the Authorization process, a User will have obtained the **exact number of Associations** discovered in his object. However, a user's **Role** in the application will be decided by the **highest rank** found amongst his valid Entitlement attributes.

The Rank of Each Role is determined based on the privileges associated with it. The **Administrator** Role is always the most powerful, followed by the **Operator** Role. **Custom Roles** and the **User** Role are sorted dynamically, using an algorithm which calculates their hierarchy according to the features they have access to. If a Custom Role has identical privileges with the default User role, the Custom Role is ranked higher. If two Custom Roles have identical privileges, their rank is chosen arbitrarily.

Below we demonstrate how to enable and configure Roles&Associations Provisioning during LDAP, OIDC and SAML authentication.
 
### How to configure LDAP Roles Autoprovisioning:
1) Login as an admin to PowerDNS Admin.
2) Go to Settings --> Authentication.
3) Under Authentication, select LDAP.
4) Disable Group Security, if enabled.
5) Click the Radio Button for Roles Autoprovisioning.
6) Fill in the required info:

* Role Provisioning field - your_LDAP_Field.
* Urn prefix - your_URN_Prefix.

7) Enable Purge Roles If Empty, if you so wish, and click confirm when the prompt appears.
8) Click Save.

<a href="https://ibb.co/189yxmB"><img src="https://i.ibb.co/yW8vJQK/Screenshot-2021-09-13-at-13-39-33-Authentication-Settings-Power-DNS-Admin.png" alt="Screenshot-2021-09-13-at-13-39-33-Authentication-Settings-Power-DNS-Admin" border="0"></a>

### How to configure OIDC Roles Autoprovisioning:
1) Login as an admin to PowerDNS Admin.
2) Go to Settings --> Authentication.
3) Under Authentication, select OpenID Connect OAuth.
4) Click the Radio Button for Roles Autoprovisioning.
5) If "Autoprovision Account Name property" and "Autoprovision Account Description property" fields are filled, you will be warned that both features can not be enabled at the same time. This means that if Roles Autoprovisioning is enabled, the other feature is automatically disabled and vice versa.

6) Fill in the required info:

* Role Provisioning field - your_OIDC_Field.
* Urn prefix - your_URN_Prefix.

7) Enable Purge Roles If Empty, if you so wish, and click confirm when the prompt appears.
8) Click Save.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/SDkB2qw/Screenshot-2021-09-13-at-14-19-42-Authentication-Settings-Power-DNS-Admin.png" alt="Screenshot-2021-09-13-at-14-19-42-Authentication-Settings-Power-DNS-Admin" border="0"></a>

### How to configure SAML Roles Autoprovisioning:
1) Login as an admin to PowerDNS Admin.
2) Go to Settings --> Authentication.
3) Under Authentication, select SAML.
4) Click the Radio Button for Roles Autoprovisioning.

6) Fill in the required info:

* Role Provisioning field - your_SAML_Field.
* Urn prefix - your_URN_Prefix.

7) Enable Purge Roles If Empty, if you so wish, and click confirm when the prompt appears.
8) Click Save.

<a href="https://ibb.co/Y35gC6S"><img src="https://i.ibb.co/f23JgbW/saml-autoprovision.png" alt="SAML-Autoprovision-Settings" border="0"></a>

At the time of writing, our team is currently working on another provisioning feature on top of the **generic Oauth** Authentication Protocol.