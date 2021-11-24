Our team specializes on identity security, and as such, cannot stress enough the importance of external authentication services, such as OIDC or SAML. However, we understand that in some limited scenarios, Local DB authentication is the only possible solution. For this reason, we have increased the security of local authentication, by introducing [Local Password Quality Requirements](https://github.com/ngoduykhanh/PowerDNS-Admin/pull/1054) and the option to [force OTP authentication](https://github.com/ngoduykhanh/PowerDNS-Admin/pull/1051) for all local users in every login. Both of these features have been requested by the community, in issues [#989](https://github.com/ngoduykhanh/PowerDNS-Admin/issues/989) and [#1010](https://github.com/ngoduykhanh/PowerDNS-Admin/issues/1010) respectively.


### Local Password Complexity Requirements

The password requirements being enforced are a subset of the [LDAP Wiki Password Quality Policy](https://ldapwiki.com/wiki/Password%20Quality).

When choosing a password, users are provided with interactive feedback, assisting them in creating a secure password.

<a href="https://ibb.co/9VJmBM0"><img src="https://i.ibb.co/MGbyKXH/Password-Policy.png" alt="Password-Policy" border="0"></a>

Attributes such as the minimum length, the minimum number of capital letters, or the minimum number of special characters required can be configured in admin settings.

<a href="https://ibb.co/275bQLk"><img src="https://i.ibb.co/1fbS5pm/Authentication-General-Settings.png" alt="Authentication-General-Settings" border="0"></a>

### Enable OTP on first Login

If this feature is enabled, all users, including existing ones, are forced to use OTP two-factor authentication.


The users are provided with a new template that shows their QR code on the first login after the setting is enabled.
<a href="https://ibb.co/dKHPMyZ"><img src="https://i.ibb.co/BsYy3Rk/Enable-OTP-Login.png" alt="Enable-OTP-Login" border="0"></a>