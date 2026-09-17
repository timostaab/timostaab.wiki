<img alt="Touch ID Sudo" src="https://raw.githubusercontent.com/timostaab/timostaab/92436d2a0b9edc3d88d02780e655ffd68ca723ff/assets/Touch-ID-Sudo.png" width="256">

macOS's Secure Enclave can generate and store a hardware-backed SSH key, protected by Touch ID. Use the `sc_auth` command-line tool to create and manage these identities.

### Create the identity

Generate a new CTK (CryptoTokenKit) identity, protected by biometric authentication:

```sh
sc_auth create-ctk-identity -l ssh -k p-256-ne -t bio
```

Verify the identity was created successfully:

```sh
sc_auth list-ctk-identities
```

### Configure SSH to use the identity

Add a host entry to your SSH configuration file (`~/.ssh/config`) that references the key and the security key provider library:

```sshconfig
Host remote
	HostName <bind_address>
	IdentityFile ~/.ssh/id_ecdsa_sk_rk
	SecurityKeyProvider /usr/lib/ssh-keychain.dylib
```

When you connect to `remote`, SSH prompts for Touch ID instead of a passphrase.

### Command reference

The following options are available when creating a CTK identity:

```console
COMMANDS - CTK Identity
	create-ctk-identity -l label -k p-256|p-384|p-521|p-256-ne|p-384-ne [-t bio|none] [-N CN] [-E emailAddress] [-U OU] [-O O] [-L L] [-S ST] [-C C] Create an CTK Identity.
		-l label
				Specifies the key label
		-k p-256|p-384|p-521|p-256-ne|p-384-ne
				Specifies the key type. The "-ne" suffix means non-exportable variant of key
		-t bio|none
				Specifies private key protection
		-N CN
				Specifies certificate Common Name. If not specified the label is used instead
		-E emailAddress
				Specifies certificate Email Address
		-U OU   Specifies certificate Organizational Unit Name
		-O O    Specifies certificate Organization Name
		-L L    Specifies certificate Locality Name
		-S ST   Specifies certificate State Or Province Name
		-C C    Specifies certificate Country Name
```