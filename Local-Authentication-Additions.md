Our team specializes on identity security, and as such, cannot stress enough the importance of external authentication services, such as OIDC or SAML. However, we understand that in some limited scenarios, Local DB authentication is the only possible solution. For this reason, we have increased the security of local authentication, by introducing [Local Password Quality Requirements](https://github.com/ngoduykhanh/PowerDNS-Admin/pull/1054) and the option to [force OTP authentication](https://github.com/ngoduykhanh/PowerDNS-Admin/pull/1051) for all local users in every login. Both of these features have been requested by the community, in issues [#989](https://github.com/ngoduykhanh/PowerDNS-Admin/issues/989) and [#1010](https://github.com/ngoduykhanh/PowerDNS-Admin/issues/1010) respectively.


### Local Password Strength Checks

Administrators can now choose between two ways to ensure that new Users have a secure password. They can either use a conventional password strength checker, which can be configured according to the administrators' needs, or they can rely on the _zxcvbn_ library for heuristic password strength checks.

The former solution offers more direct user guidance and is heavily customizable, while the latter is a widely-used library, even featuring detection of leaked online passwords.

<a href="https://ibb.co/9VJmBM0"><img src="https://i.ibb.co/MGbyKXH/Password-Policy.png" alt="Password-Policy" border="0"></a>

The password requirements being enforced are a subset of the [LDAP Wiki Password Quality Policy](https://ldapwiki.com/wiki/Password%20Quality).
When choosing a password, users are provided with interactive feedback, assisting them in creating a secure password.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/K7WtfPb/password-library.png" alt="Password-Library" border="0"></a>

The enforcement method can be chosen in Administrator Settings. For the conventional password strength check, attributes such as the minimum length, the minimum number of capital letters, or the minimum number of special characters required can also be configured there, while for the heuristic strength checking method, a level of complexity can be chosen.

<a href="https://ibb.co/q5bYKXr"><img src="https://i.ibb.co/zJKVpj4/password-settings.png" alt="Authentication-General-Settings" border="0"></a>

### Enable OTP on first Login

If this feature is enabled, all users, including existing ones, are forced to use OTP two-factor authentication.


The users are provided with a new template that shows their QR code on the first login after the setting is enabled, along with a secret code to paste in an Authenticator app, as an alternative.
To ensure that the 2FA system has been set up correctly, users are forced to give a valid generated OTP token before they proceed.
<a href="https://ibb.co/0GTP57K"><img src="https://i.ibb.co/Tg6zyf1/otp-welcome.png" alt="OTP-Welcome" border="0"></a>