PowerDNS-Admin is an administrative tool that may be used by organizations featuring multi-level dev-ops and helpdesk IT departments, or even by clients or users subscribed to a DNS service. In such cases, finer control is needed over who can be trusted with access to specific resource types and certain parts of the application.

Previous versions of the application provided three roles: the "Administrator" and "Operator", which were administrative roles, and the non-administrative "User" role. There was little difference between the "Administrator" and "Operator" roles, mostly in Setting access, and all unprivileged users were lumped into the "User" role, with global settings controlling access to features such as Domain creation/removal and History. The granularity of these roles was not sufficient for some use cases. While some non-administrative Users may need access to create a new Domain, for example, granting all users of the application permission to create a Domain is a potential vulnerability.

This update adds a "Roles" tab to the administrative menu. Administrators can always access this tab, while Operator access to Roles can be toggled. The "Roles" tab lists all existing Roles and gives the option to create a new custom Role, edit the existing ones, or remove any non-standard Roles.

All custom roles are built upon the limited "User" role. Administrator or Operator privileges cannot be simulated by any new Role.
### Role Privileges Chart
<a href="https://ibb.co/qC73qHC"><img src="https://i.ibb.co/FXmLZQX/Power-DNS-Admin-Role-Privileges.png" alt="Power-DNS-Admin-Role-Privileges" border="0"></a>
* A tick  (✔) indicates the Role can always perform this action
* A cross (✖) indicates the Role can never  perform this action
* **OPT** indicates that this action can be enabled or disabled for this Role through its Settings.

When editing a role, the edit-role template is comprised of 4 sections (Edit role, DNS Record Access, Access control and specific permissions control).


On the DNS Record Access, an administrative user can define the record types a user assigned to this role can access (Read or Write) for forward or reverse zones.

On the Specific Permissions control section, the role can be restricted from having the following permissions:
- ### History access
    - access to history of domains the user owns
- ### Domain creation
    - ability to create a new domain
- ### Domain removal
    - ability to remove a domain the user owns
- ### DNSSEC configuration
    - ability to toggle DNSSEC for a domain a non administrative user owns.
- ### View and edit all domains
    - ability to access all domains

The "View and edit all domains" setting for non-administrative users allows them to view a domain and manage its records, including creating new records and editing or deleting current records, however it does not give the user ownership of that domain. Therefore, even if the "History access" or "Domain removal" settings are enabled for a non-administrative Role, users who have this Role cannot view the history of all Domains or remove all Domains. Of course, ownership can still be granted to a user in order to have the features mentioned above.

Finally, the "Records" Setting page has been removed, along with some Basic settings regarding global User access to Domain Creation, Domain Removal, History records and DNSSEC configuration, as they were deprecated and moved to each Role's edit page.

## Compatibility with previous versions
You must execute `flask db upgrade` before running PowerDNS-Admin with the Custom Roles feature, if you are coming from a previous version.

The upgrade process does not affect existing users or existing Role behaviour. Specifically:

1. After upgrading, all users keep their existing Roles.
2. The defualt "Administrator" role behaviour remains unchanged.
3. The default "Operator" role is initially unchanged, with all the togglable features enabled.
4. The default "User" role has all options initially disabled, meaning that, for example, you will have to reselect "Allow user to create domain" for the User role, if you were using that setting previously.


## Known Issues
 - When viewing a Domain's records, a [bug](https://github.com/PowerDNS-Admin/PowerDNS-Admin/issues/1098) occurs and special HTML characters in Record text fields (such as the comment, or a TXT record's data) are automatically escaped and replaced with their encoded version. For example, `<` is encoded as `&lt;`, while `&` is encoded as `&amp;`.
If a special HTML character is located inside a Record in which the user has Read-only access, this bug actually edits its content, meaning that the user is not allowed to Apply any changes they have made to that Domain, as they supposedly try to edit a Record type they do not have access to. Making matters worse, every encoded HTML character starts with `&`, so changes are made recursively and comments can become infinitely long.
Until this breaking bug is fixed, our workaround is either to remove such special characters from comments, or to give Write access to the record type of the problematic record.


## Screenshots in function

<a href="https://ibb.co/x6sHTY3"><img src="https://i.ibb.co/yqRSjpV/powerdns-admin-manage-roles-cr.png" alt="powerdns-admin-manage-roles" border="0"></a>

The new "Manage Roles" page for administrators.

<a href="https://ibb.co/qytHxyk"><img src="https://i.ibb.co/zny3NnG/powerdns-admin-edit-role-cr.png" alt="powerdns-admin-edit-role" border="0"></a>

The new "Edit Roles" page for editing a Custom non-administrative Role.

<a href="https://ibb.co/MRLJLmD"><img src="https://i.ibb.co/0f3z3xj/powerdns-admin-history-edit-role-cr.png" alt="powerdns-admin-history-edit-role" border="0"></a>

Custom History messages. The current user is an Operator, and as you can see from the administrative bar on the left, they do not have access to Domain Creation and Domain Removal. They also cannot Manage Roles. All these disabled features can be toggled back on by an administrator.