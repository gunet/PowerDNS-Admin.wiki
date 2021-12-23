Provisioning the roles and the associations of a user based on an attribute in his object is widely regarded as an extremely useful practice. Larger organizations often have many active applications such as PowerDNS-Admin. Therefore, the need arises for there to be a central management mechanism that monitors every application available. 

Such mechanism, in its complete form, is tailored for projects/applications like PowerDNS-Admin, as it provides an automated and mistake proof flow that can be reiterated across multiple Authentication Providers that PDA already utilizes. 

While fragments of auto provisioning, especially regarding roles, were already here and there in PDA, the methods were either **protocol specific** (e.g. the _LDAP group membership_), **not completed** (e.g. the _OIDC Account autoprovisioning_, which focused on User-Account associations & Account auto-creations), or **Administrator-oriented** (e.g. the _SAML attribute_ used to get admin status from). Thus, we introduced the encoding of all privileges in a URN syntax value, that all authentication services can convey via a corresponding **attribute**. 

In general, specifics about this attribute like it's _title_ or its _semantic_ within the context of a project (or within the context of a Authentication Provider) are left up to the project manager's discretion. The only limitation is that it should only consist of **Directory or ASCII type Strings**. There is a wide range of attributes that fulfil this criterion amongst different Authenticating Protocols, however a good example is [eduPersonEntitlement](https://www.switch.ch/aai/support/documents/attributes/edupersonentitlement/).

The allowed syntax for records inside the attribute of the user's object is:

```text.
if PDA-Role∈[Administrator, Operator]:
    syntax:=prefix:"powerdns-admin":PDA-Role
else:
    syntax:=prefix:"powerdns-admin":PDA-Role:<domain>:<account>

where prefix is given by an admin of PDA in the configurable field "ADVANCE:Urn prefix".
```

Some examples complying with the syntax above are:
> **urn:mace:organization.com:powerdns-admin:Administrator**  _(to set user as a Administrator)_
> **urn:mace:organization.com:powerdns-admin:Administrator**  _(to set user as a Administrator)_
> **urn:mace:organization.com:powerdns-admin:Administrator**  _(to set user as a Administrator)_
> **urn:mace:organization.com:powerdns-admin:Administrator**  _(to set user as a Administrator)_


Note: To use Roles&Associations Provisioning in it's fullest potential, the domains and the accounts provided in the entries must already exist, or else entries with no match in the local db will be skipped.

In order to keep users' privileges in-sync between the PDA's database and the LDAP, OIDC or SAML, when no valid "powerdns-admin" values are found for the logged-in user, PDA will purge all privileges from the local database for this user. To avoid unintentional wipe outs of existing PDA privileges especially when admins enable this feature for the first time, the option "Purge Roles if empty" is also available. If toggled on, LDAP/OIDC/SAML entries that have no valid "powerdns-admin" records to their object's attribute, will lose all their associations with any domain or account, also reverting to a PDA-User in the process, despite their current role in the local db. If toggled off, in the same scenario they get to keep their existing associations and their current PDA-Role. 

PowerDNS-Admin Auto provisioning follows an additive policy regarding User's Associations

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