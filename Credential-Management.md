Various Orion processes ([[discovery]], polling) work with credentials that are stored in Orion.

Since NPM 12.3. it's possible to create credentials using Orion SDK verbs.

## Verbs

The Orion.Credentrials entity provides following verbs to create Orion credentials. Parameters are listed in C# syntax.

### Create SNMPv1, v2 and v2c credentials

```csharp
public long CreateSNMPCredentials(
	string name, 
	string community,
	string owner = "Orion")
```

<param ref="name">Required. Credentials name.</param>
<param ref="community">Required. Community string</param>
<param ref="owner">Optional. Credential owner. Default value = Orion</param>
<returns>ID of the newly created Orion.Credential instance.</returns>

_Supported since: NPM 12.2_

### Create SNMP v3 credentials

```csharp
public long CreateSNMPv3Credentials(
	string name, 
	string username,
	string context, 
	string authenticationMethod, string authenticationPassword, bool isAuthenticationPasswordKey, 
	string privacyMethod, string privacyPassword, bool isPrivacyPasswordKey,
	string owner = "Orion")
```

<param ref="name">Required. Credentials name.</param>
<param ref="username">Required. Username.</param>
<param ref="context">Required. Context.</param>
<param ref="authenticationMethod">Required. Authentication method (None, MD5, SHA1).</param>
<param ref="authenticationPassword">Required. Authentication password. Value can be empty.</param>
<param ref="authenticationKeyIsPassword">Required. Is authentication key password (True, False).</param>
<param ref="privacyMethod">Required. Privacy method (None, DES56, AES128, AES192, AES256).</param>
<param ref="privacyPassword">Required. Privacy password. Value can be empty.</param>
<param ref="privacyKeyIsPassword">Required. Is privacy key password (True, False).</param>
<param ref="owner">Optional. Credential owner. Default value = Orion</param>
<returns>ID of the newly created Orion.Credential instance.</returns>

_Supported since: NPM 12.2_

### Create UserPassword (WMI) credentials

These credentials are applicable for WMI discovery/polling and application monitors.

```csharp
public long CreateUsernamePasswordCredentials(
	string name, 
	string username, 
	string password,
	string owner = "Orion")
```

<param ref="name">Required. Credentials name.</param>
<param ref="username">Required. Credential username</param>
<param ref="password">Required. Credential password.</param>
<param ref="owner">Optional. Credential owner. Default value = Orion</param>
<returns>ID of the newly created Orion.Credential instance.</returns>

_Supported since: NPM 12.2_