# Vault-ssh-otp

A basic shell script that simplifies or fully automates 
logging in to an SSH host with Hashicorp Vault OTP (One-time Password),
for use cases when running the Vault CLI is not possible or not desired.

- ***Features include ⌄⌄⌄***
 - Configure and use interactively to generate many OTPs
in a single session. By default, it will store its configuration,
and keep renewing the access token needed to fetch OTPs.
- Run fully non-interactively in automation without stored configuration
- Login to an SSH host with a single command completely hiding the OTP 
- Copyt OTP to clipboard without revealing it

---

## Prerequisites

It is assumed that the SSH host is configured with Vault-SSH-Helper,
and Vault is configured to issue [One-time SSH passwords](https://developer.hashicorp.com/vault/docs/secrets/ssh/one-time-ssh-passwords).

It is recommended but not required to use One-time SSH passwords
in combination with [Signed SSH certificates](https://developer.hashicorp.com/vault/docs/secrets/ssh/signed-ssh-certificates).
Vault documentation doesn't explicitly mention at the time of writing
that this can be achieved by setting `AuthenticationMethods publickey,keyboard-interactive`
in the `sshd_config` file when both Signed SSH certificates
and One-time SSH passwords are configured for a host.

## How does Vault SSH One-time Password work

Vault's SSH OTP implementation is dynamic, and it offers some unique 
advantages over the traditional static TOTP concept (Time-based One-time Password). 
Dynamic means that both the OTP producer, the user, and the consumer, the SSH host, 
must contact the Vault server to obtain and redeem an OTP, 
respectively, while static OTPs can be generated and used off-line.

Vault's dynamic OTP is truly one-time because the server revokes each OTP
during the first use, while a static TOTP remains valid throughout 
its duration regardless of the number of uses, and it's up to each
integration maintainer to implement additional measures (e.g. keep track
of used OTPs).

In addition, each Vault issued OTP is bound by policy to an IP address
or set of addresses one of which the SSH host must listen on in order to accept the OTP,
and also bound to the username that will be accepted for the SSH connection.

The public IP addresses of SSH hosts are registered in said policy by an administrator,
and these cannot be changed when requesting an OTP. The username and the private
IP address can be specified at the time of requesting the OTP but only within allowed
limits also set by the policy.

This combination of constraints ensures that each OTP is only valid for a predefined
SSH host and username combination, and only for a single login session.

### Caution

It's a good idea to leave yourself a backdoor in case the Vault server becomes
unavailable or otherwise inaccessible. When enabling SSH OTP on a public interface, consider running a backup SSH server that only listens on a private IP address,
accessible via a WireGuard tunnel, and not configured with OTP.

---
## Examples

### _Interactive use, assuming configured script and a valid session_

Save OTP in environment variable (script mode)
```sh
~/ OTP=$(vault-ssh-otp -i -s)
~/ echo $OTP
5c156170-af92-a77a-b158-725587b1cb3a
```

Copy OTP to clipboard
```sh
~/ vault-ssh-otp -i -c
OTP copied to clipboard
```

SSH in to host automatically providing OTP (sshpass)
```sh
~/ vault-ssh-otp -i -p ssh-host.example.com
# Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0)
# ...
# Last login: Sat Nov 28 14:02:11 2026 from 1.2.3.4
ubuntu@ssh-host:/# _
```

Execute command on SSH host automatically providing OTP (sshpass)
```sh
~/ vault-ssh-otp -i -p ssh-host.example.com ls -l /home
total 4
drwxr-xr-x 21 ubuntu  ubuntu  4096 Nov 29 12:03 ubuntu
```

Get an OTP for the configured IP address and policy default username
```sh
~/ vault-ssh-otp -i
 
    IP address:      10.0.0.12
    Username:        ubuntu
    Expires in:      30 seconds

    OTP:             4e5da15a-a4bd-9a10-afff-99dba9770c0c
```

Change username or IP
```sh
~/ vault-ssh-otp
Enter IP address [10.0.0.12]: 10.0.0.45
 
    IP address:      10.0.0.45
    Username:        ubuntu
    Expires in:      30 seconds

    OTP:             93c1a263-ac69-ac9b-5d57-0ccfd13a0534
```

```sh
~/ vault-ssh-otp -i -u
Enter username [ubuntu]: admin
 
    IP address:      10.0.0.45
    Username:        admin
    Expires in:      30 seconds

    OTP:             4fc59acf-f154-7f08-872b-d0f79757a1f5
```

### _Non-interactive use, assuming no existing configuration and session_

Configure via command line arguments, store nothing on disk
```sh
~/ vault-ssh-otp -m -s -e host=https://vault.example.com \
    path=/ssh role=get-otp otp_ip=10.0.0.15 otp_username=admin \
    username=otp_user "password=s3cr3t!"
091eb94d-2fdb-b848-3610-4dfb95d9c3ac
```

Execute command on SSH host automatically providing OTP, using existing token, store nothing on disk
```sh
~/ vault-ssh-otp -m -s -p -e host=https://vault.example.com \
    path=/ssh role=get-otp otp_ip=10.0.0.15 otp_username=admin \
    token=hvs.CAESILZCW_kzAMdhk... ssh-host.example.com ls -l /home
total 4
drwxr-xr-x 21 ubuntu  ubuntu  4096 Nov 29 12:03 ubuntu
```

Execute commands on many SSH hosts automatically providing OTP for reach login, and reusing  the access token, store nothing on disk
```sh
~/ TOKEN=$(vault-ssh-otp -s -m -e -a host=$HOST path=$ENGINE_PATH role=$ROLE  \
      otp_ip=10.0.0.25 username=$TOKEN_USERNAME "password=$PASSWORD"); \
  vault-ssh-otp -s -m -e -p host=$HOST path=$ENGINE_PATH role=$ROLE otp_ip=10.0.0.25 \
      otp_username=ubuntu token=$TOKEN ssh-host-1.example.com ls -l /home; \
  vault-ssh-otp -s -m -e -p host=$HOST path=$ENGINE_PATH role=$ROLE otp_ip=10.0.0.42 \
      otp_username=admin token=$TOKEN ssh-host-2.example.com ls -l /usr/local/bin; \
  unset PASSWORD
  unset TOKEN
  total 4
  drwxr-xr-x 21 ubuntu  ubuntu  4096 Nov 29 12:03 ubuntu
  total 20
  -rwxrwxr-x 1 ubuntu ubuntu 11053 Dec  1 08:28 vault-ssh-otp
  -rw-rw-r-- 1 ubuntu ubuntu  7863 Dec  1 08:28 vault-ssh-otp-fn
```

### _Mixed use_

Configure via command line and terminal, get many OTPs
```sh
~/ vault-ssh-otp -n -e host=https://vault.example.com path=/ssh \
    role=get-otp otp_ip=10.0.0.15 otp_username=admin username=otp_user
~/ 
~/ vault-ssh-otp -i
Username [otp_user]:
Password:
Lokin OK

    IP address:      10.0.0.212
    Username:        ubuntu
    Expires in:      30 seconds
    
    OTP:             d267fd24-14f3-1fd8-29a6-49ada52299d9
~/
~/ vault-ssh-otp -u
Enter IP address [10.0.0.15]: 10.0.0.42
Enter username [ubuntu]: admin

    IP address:      10.0.0.42
    Username:        admin
    Expires in:      30 seconds
    
    OTP:             bd750cef-7d7d-eacb-32ca-9434d07deeb7
```

### _Interactive use, assuming no existing configuration or session_

Configure interactively once, then login to many SSH hosts
```sh
~/ vault-ssh-otp -p ssh-host.example.com
Enter Vault URL: https://vault.example.com
Enter mount path [/ssh]:
Enter role name: get-otp
Username []: otp_user
Password: 
Login OK
Enter IP address []: 10.0.0.15
# Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0)
# ...
# Last login: Sun Nov 29 12:42:15 2026 from 1.2.3.4
ubuntu@ssh-host:/# _
ubuntu@ssh-host:/# logout
Connection to ssh-host.example.com closed.
~/
~/ vault-ssh-otp -u -p ssh-host-2.example.com
Enter IP address [10.0.0.15]: 10.0.0.42
Enter username [ubuntu]: admin
# Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0)
# ...
# Last login: Sun Nov 29 12:42:24 2026 from 1.2.3.4
admin@ssh-host-2:/# _
```

## About this script

This script uses `curl` to make requests to Vault API to get SSH OTPs or automatically 
login to an SSH host hiding the OTP. Its features aim to support both interactive 
use by a human via a terminal, and non-interactive use in automation by machines. 

### Dependencies 

The base dependencies that must be installed to use this script are `curl` and `jq`.

POSIX compliant `stty`, `mkdir`, `chmod` and `rm` are required.

Feature related dependencies are `xclip` for the copy to clipboard feature,
and `sshpass` for automatic SSH OTP login.

### Installation

Copy the script file to a location on you PATH, and the manual file to a MANPATH, e.g.

```sh
~/ git clone git@github.com:marekful/vault-ssh-otp.git
~/ cd vault-ssh-otp
~/valult-ssh-otp sudo cp vault-ssh-otp /usr/local/bin/
~/valult-ssh-otp sudo cp vault-ssh-otp.1.gz /usr/share/man/man1/
~/valult-ssh-otp sudo chmod +x /usr/local/bin/vault-ssh-otp
~/valult-ssh-otp cd ~
~/
~/ # View the manual page
~/ man vault-ssh-otp
~/
~/ # Run the script
~/ vault-ssh-otp
```

### Manual

```
NAME

vault-ssh-otp - Obtain and use Hashicorp Vault SSH One-time Passwords

SNOPSIS

vault-ssh-otp [-i | --no-ip-prompt] [-u | --user-prompt] [-p | --sshpass]
              [-f=<path> | --config-dir=<path>] [r | --remove-config] [-x | --unset-session]
              [-d | --logout] [-t | --token-info] [-c | --copy] [-s | --script-mode]
              [-m | --memory] [-e | --parse-args] [-n | --config-ony | --no-otp] 
              [<key>=<value> <key>=<value> ...]
              [<ssh-host> [<ssh-command>]]

DESCRIPTION

In its most basic form without any command line arguments, vault-ssh-otp will ask
the user to enter each configuration value via the terminal,  and store the
configuration (except the password) at the default location (~/.config/vault-ssh-otp). 

Following successful configuration, the session token is reused and renewed  
during subsequent OTP requests until its explicit maximum TTL allows.

It can also be used fully non-interactively, configured via the command line or
configured via files, to login or to execute commands on the remote host,
optionally without storing or reading anything from disk, and some
combination of these.

OPTIONS

-i, --no-ip-prompt

When an OTP IP address has already been given in the session, reuse it without
prompting for IP address. 

-u, --username-prompt

By default, the OTP username prompt will not be presented to the user, resulting in
the policy default username being assigned to the generated OTP. Use this switch to
enter a different username in interactive mode.

-ip=<ip-address> | --otp_ip=<ip-address>

Provide the IP address for the next OTP. This can be used in interactive mode to skip
the IP address prompt.

-user=<username> | --otp_username=<username>

Provide the username for the next OTP. This can be used in interactive mode to skip
the username prompt.

-f=<path> | --config-dir=<path>

Override the default configuration directory location. If path doesn't exist, 
a directory will be created, or it can point to an existing directory.

-r | --remove-config

Delete the configuration directory, and exit. Use in combination 
with -f=<path> (--config-dir=<path>) to remove a non default configuration directory.

-e | --parse-args

Parse configuration values from command line keyword arguments. When this option
is specified, configuration is expected as space separated key-value pairs in the form
of <key>=<value> <key>=<value> etc.

If the value contains any special characters or spaces, quote the whole key-value
pair not just the value, e.g. "password=$Tr0ng!".

Mandatory keyword arguments
    host, path, role, otp_ip AND
      username, password
      OR
      token

Optional keyword argument
    otp_username

When otp_username is not provided, the previously configured value will be used
if exists, or the policy default otherwise.

-m | --memory

Do not use the disk at all for storing or reading configuration. Use in combination
with -e (--parse-args) to keep everything in memory, and discard once the script finished.

-n | --no-otp | --config-only

Store configuration on disk and exit. Don't attempt OTP request. Use in combination with -e (--parse-args).

-t | --token-info

Print information about the current access token.

-a | --access-token

Print the current access token and exit. This will run in script mode, and can be used
to save an access token, and execute commands on many hosts. Use wiht -m (--memory) to avoid storing the token on disk.

-x | --unset-session

Delete the locally held access token keeping all other configuration, and exit.

-d | --logout

Send a revoke token request, and exit.

-c | --copy

Do not print the obtained OTP just copy to clipboard. `xclip` is required to use this feature.

-s | --script-mode

Do not print anything except the OTP (or the result of <ssh-command>). 
Useful to save OTP in variable or pipe to other command. Errors will still 
be printed when exits with non-zero return code.

-p | --sshpass

Get an OTP, and automatically login to a host. When using this option, the SSH host
must be specified on the command line. This can be used in interactive mode, 
e.g. with a valid session on disk

    vault-ssh-otp -i -p ssh-host.example.com

or in non-interactive mode when passing configuration on the command line, e.g.

    vault-ssh-otp -e -p host= path= role= ... ssh-host.example.com

A command argument can be appended after the hostname, e.g.

    vault-ssh-otp -i -p ssh-host.example.com ls -la /home

This option requires the `sshpass` program to be installed.
```
