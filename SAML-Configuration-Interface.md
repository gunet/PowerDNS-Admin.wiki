**PowerDNS**-Admin has offered **SAML** authentication for years, but in order to be enabled and set up, it had to be painstakingly configured in the development configuration file. Moreover, some useful settings and flags were not togglable through the config, and required editing the source code to be accessed. This [feature](https://github.com/PowerDNS-Admin/PowerDNS-Admin/pull/1082) exposes all useful SAML settings in the UI, while providing rich help material to assist the user.

<a href="https://ibb.co/NS5XZt5"><img src="https://i.ibb.co/tXgS8Qg/saml-settings1.png" alt="saml-settings1" border="0"></a>
<a href="https://ibb.co/mHMFkz1"><img src="https://i.ibb.co/sFMJn3k/saml-settings2.png" alt="saml-settings2" border="0"></a>
<a href="https://ibb.co/bdcDtb0"><img src="https://i.ibb.co/YjHwg0C/saml-settings4.png" alt="saml-settings3" border="0"></a>

You may notice that all the Binding settings have been disabled.
The python3-saml library currently supports **only** the **Redirect** binding for **IDP** endpoints.

For Service Providers **(SP)**, the Assertion Consumer Service **(ACS)** endpoint supports **HTTP-POST** binding,
while the Single Logout Service **(SLS)** endpoint uses **HTTP-Redirect**.

Therefore, to protect users from using unsupported features, these settings are not
editable on the front end SAML interface.

Minor fixes, such as graceful handling of errors, were also introduced, but the goal of this feature is to bring existing functionality to surface and make it more usable, and **NOT** to further improve it.