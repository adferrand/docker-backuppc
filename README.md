# &nbsp;![](https://raw.githubusercontent.com/adferrand/docker-backuppc/main/images/logo_200px.png) adferrand/backuppc
[![](https://img.shields.io/badge/tags-4%20latest-lightgrey.svg)](https://github.com/adferrand/docker-backuppc)
[![GitHub Release](https://img.shields.io/github/v/release/adferrand/docker-backuppc)](https://github.com/adferrand/docker-backuppc/releases)
[![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/adferrand/docker-backuppc/main.yml)](https://github.com/adferrand/docker-backuppc/actions/workflows/main.yml?query=branch%3Amain)

* [Container features](#container-features)
* [About BackupPC](#about-backuppc)
* [Basic usage](#basic-usage)
* [Data persistency](#data-persistency)
	* [POSIX rights](#posix-rights)
	* [SSH keys](#ssh-keys)
* [Web UI authentication](#web-ui-authentication)
	* [File authentication](#file-authentication)
	* [Active Directory / LDAP](#active-directory--ldap)
	* [Advanced configuration](#advanced-configuration)
* [Web UI SSL encryption](#web-ui-ssl-encryption)
	* [Self-signed certificate](#self-signed-certificate)
	* [Your own certificate](#your-own-certificate)
	* [Advanced SSL use](#advanced-ssl-use)
* [SMTP configuration for notifications](#smtp-configuration-for-notifications)
	* [Relay notifications to a local SMTP server](#relay-notifications-to-a-local-smtp-server)
	* [Advanced SMTP configuration](#advanced-smtp-configuration)
* [Upgrading](#upgrading)
	* [Move an existing BackupPC v3.x into the container](#move-an-existing-backuppc-v3x-into-the-container)
* [Miscellaneous](#miscellaneous)
	* [Hostname](#hostname)
	* [Metrics](#metrics)
	* [Timezone](#timezone)
	* [Shell access](#shell-access)
	* [Legacy version](#legacy-version)

## Container features

This container gives you a BackupPC instance that is ready to use and easy to maintain.

* It runs a full BackupPC 4.x or 3.x. It supports all the backup protocols of BackupPC.
* An embedded lighttpd server exposes the BackupPC Admin Web UI (the "web UI") on port 8080. The web UI uses HTTP, or HTTPS with a self-signed certificate.
* At the first start of a new container, the container upgrades the existing BackupPC configuration and pool. You can use this to move a BackupPC v3.x installation into the container.
* The image uses Alpine Linux as its base, to keep it small.

## About BackupPC

![BackupPC Logo](https://backuppc.github.io/backuppc/images/logos/logo320.png)

BackupPC is free, self-hosted backup software.
It backs up remote hosts with protocols such as rsync, SMB, and tar.
It supports full and incremental backups.
It can restore a complete copy of the files from any backup.
From version 4, BackupPC stores backups as reverse deltas and does not use hard links.

For more information and usage, see the [BackupPC documentation](https://backuppc.github.io/backuppc/BackupPC.html).

## Basic usage

To test BackupPC, create a new container with this command.
**Do not use this basic usage in production.**

```bash
docker run \
    --name backuppc \
    --publish 80:8080 \
    docker.io/adferrand/backuppc
```

Docker downloads the latest BackupPC 4.x image if necessary, then starts the container.
When the container runs, open `http://YOUR_SERVER_IP/` in a browser to get access to the web UI.

The default credentials are:
- **username:** backuppc
- **password:** password

You can now test your BackupPC instance.

This basic usage has two problems:
* Docker keeps the BackupPC configuration and pool in anonymous volumes. You have little control over these volumes. See [Data persistency](#data-persistency).
* The web UI uses HTTP, which is not secure. An attacker can read your username, your password, and the data that you get from the web UI. See [Web UI SSL encryption](#web-ui-ssl-encryption).

## Data persistency

You must keep your backups safe when you remove or replace the container.
The container declares three volumes:

| Volume | Contents |
| --- | --- |
| `/etc/backuppc` | The BackupPC configuration, in particular `config.pl` and the hosts configuration. |
| `/home/backuppc` | The home directory of the `backuppc` user, which runs BackupPC. It contains the `.ssh` directory with the SSH keys (see [SSH keys](#ssh-keys)). |
| `/data/backuppc` | The BackupPC pool (your backups) and the logs. |

Mount these volumes on host directories to keep your backups.
Put the host directories on a large filesystem.
For example, with the host directories `/var/docker-data/backuppc/{etc,home,data}`:

```bash
docker run \
    --name backuppc \
    --publish 80:8080 \
    --volume /var/docker-data/backuppc/etc:/etc/backuppc \
    --volume /var/docker-data/backuppc/home:/home/backuppc \
    --volume /var/docker-data/backuppc/data:/data/backuppc \
    docker.io/adferrand/backuppc
```

Your BackupPC configuration, backups, and keys stay on the host when you remove and create the container again.

### POSIX rights

The container creates a `backuppc` user.
This user must have access to the mounted host directories.

By default, the `backuppc` user has UID 1000 and GID 1000.
On most hosts, these IDs belong to the first non-root user.

To use a host user with a different UID and GID, set these environment variables when you create the container:
* `BACKUPPC_UUID` (default: `1000`): the UID of the `backuppc` user.
* `BACKUPPC_GUID` (default: `1000`): the GID of the `backuppc` group.

For example:

```bash
# With user myUser (UID 1200) and group myGroup (GID 1300)
chown -R myUser:myGroup /var/docker-data/backuppc
docker run \
    --name backuppc \
    --publish 80:8080 \
    --volume /var/docker-data/backuppc/etc:/etc/backuppc \
    --volume /var/docker-data/backuppc/home:/home/backuppc \
    --volume /var/docker-data/backuppc/data:/data/backuppc \
    --env 'BACKUPPC_UUID=1200' \
    --env 'BACKUPPC_GUID=1300' \
    docker.io/adferrand/backuppc
```

### SSH keys

BackupPC uses SSH keys to back up hosts over SSH (for example, with rsync).
At the first start, the container creates the key pair `/home/backuppc/.ssh/id_rsa` and `/home/backuppc/.ssh/id_rsa.pub`.
If the private key already exists, the container keeps it.

To back up a host over SSH, add the contents of `id_rsa.pub` to the `authorized_keys` file on that host.

## Web UI authentication

The `AUTH_METHOD` environment variable (default: `file`) selects how the web UI authenticates users.
There are two methods:
* `file`: the credentials are in an htpasswd file. This is the default method.
* `ldap`: the credentials are in an LDAP directory or an Active Directory. The container connects to it to validate each login.

Both methods use HTTP Basic Authentication.
With HTTP, the browser sends the credentials as plain text.
To protect the credentials, see [Web UI SSL encryption](#web-ui-ssl-encryption).

### File authentication

Set `AUTH_METHOD=file` to use this method.

At the first start, the container creates one user with admin rights:
* The username is `backuppc`.
* The password is `password`.

The container writes these credentials to `/etc/backuppc/htpasswd`.
The lighttpd server uses this file for Basic Authentication.
The container also sets the BackupPC variable `$Conf{CgiAdminUsers}` to this username, which gives the user admin rights.

To change the admin credentials, set these environment variables when you create the container:
* `BACKUPPC_WEB_USER` (default: `backuppc`)
* `BACKUPPC_WEB_PASSWD` (default: `password`)

To change the admin credentials of an existing container:
1. Set both `BACKUPPC_WEB_USER` and `BACKUPPC_WEB_PASSWD` to the new values.
2. Create the container again.

If `/etc/backuppc/htpasswd` already exists, the container adds or updates the user only when you set both variables.
If you change the username, the old username stays in `/etc/backuppc/htpasswd`.
Remove the old username from this file manually.

### Active Directory / LDAP

Set `AUTH_METHOD=ldap` to use this method.

This method requires these environment variables:

| Environment variable | Description | Example |
| --- | --- | --- |
| `LDAP_HOSTNAME` | The LDAP hostname or IP address, with the port | `ad.example.com:389` |
| `LDAP_BASE_DN` | The LDAP base DN | `DC=example,DC=com` |
| `LDAP_FILTER` | The LDAP filter | `(&(objectClass=user)(sAMAccountName=$))` |
| `LDAP_BIND_DN` | The LDAP bind DN | `cn=backuppc,cn=users,DC=example,DC=com` |
| `LDAP_BIND_PW` | The password of the bind DN | `SuperSecretPassword` |
| `LDAP_BACKUPPC_ADMIN` | The LDAP user that gets BackupPC admin rights | `backuppcadmin` |

#### STARTTLS with LDAP

To use STARTTLS for the LDAP connection:
1. Set the optional variable `LDAP_STARTTLS=1`.
2. Mount the CA file of the LDAP server on `/etc/ldap/ca.pem` in the container.

```bash
docker run \
    --name backuppc \
    --publish 80:8080 \
    --volume /path/to/cafile/ca.pem:/etc/ldap/ca.pem:ro \
    --env 'LDAP_STARTTLS=1' \
    --env […other LDAP parameter…] \
    docker.io/adferrand/backuppc
```

### Advanced configuration

You can need more than one user.
For example, you can have several *normal* users who operate on backups, and one *admin* user who configures BackupPC.
In this case, you must configure the authentication and the admin rights manually:
* With the `file` method, use the Apache `htpasswd` utility to edit `/etc/backuppc/htpasswd`.
* To stop the creation of the default admin user, do not set `BACKUPPC_WEB_USER` and `BACKUPPC_WEB_PASSWD`. Then set the admin rights in `config.pl`.
* BackupPC gives *normal* rights to all authenticated users by default.
* To give admin rights to a user, add the username to `$Conf{CgiAdminUsers}` in `/etc/backuppc/config.pl`. With the `ldap` method, you can use `LDAP_BACKUPPC_ADMIN` instead.

This example uses the `file` method with two *normal* users, `user1` and `user2`, and one *admin* user, `admin`.
It has these conditions:
* The host directory `/var/docker-data/backuppc/etc` is mounted on `/etc/backuppc`.
* The Apache `htpasswd` utility is installed on the host.

Run these commands on the host:

```bash
htpasswd -b -c /var/docker-data/backuppc/etc/htpasswd admin admin_password
htpasswd -b /var/docker-data/backuppc/etc/htpasswd user1 user1_password
htpasswd -b /var/docker-data/backuppc/etc/htpasswd user2 user2_password
sed -ie "s/^\$Conf{CgiAdminUsers}\s*=\s*'\w*'/\$Conf{CgiAdminUsers} = 'admin'/g" \
    /var/docker-data/backuppc/etc/config.pl

docker run \
    --name backuppc \
    --publish 80:8080 \
    --volume /var/docker-data/backuppc/etc:/etc/backuppc \
    --volume /var/docker-data/backuppc/home:/home/backuppc \
    --volume /var/docker-data/backuppc/data:/data/backuppc \
    docker.io/adferrand/backuppc
```

## Web UI SSL encryption

By default, the web UI uses HTTP, which is not secure.
This section gives three ways to secure it.

### Self-signed certificate

Set the environment variable `USE_SSL` (default: `false`) to `true`.
At the first start, the container generates a self-signed certificate.
The lighttpd server then serves the web UI over HTTPS.

```bash
docker run \
    --name backuppc \
    --publish 443:8080 \
    --env 'USE_SSL=true' \
    docker.io/adferrand/backuppc
```

Open `https://YOUR_SERVER_IP/` to get access to the web UI.
Your browser shows a warning, because a public authority did not sign the certificate.

### Your own certificate

To use your own SSL certificate:
1. Merge the private key and the certificate into one `server.pem` file: `cat server.key server.crt > server.pem`.
2. Mount `server.pem` on `/etc/lighttpd/server.pem` in the container: `--volume /your/path/to/server.pem:/etc/lighttpd/server.pem`.
3. Set `USE_SSL=true`.

If `/etc/lighttpd/server.pem` exists, the container does not generate a self-signed certificate.

### Advanced SSL use

This container does not give an advanced SSL configuration.
For advanced use, we recommend a reverse proxy:
1. Run the BackupPC container without SSL.
2. Do not publish port 8080 of the BackupPC container.
3. Run a second container with an SSL reverse proxy that points to the BackupPC container.

With a reverse proxy, you can route on DNS names and use certificates from Let's Encrypt.
For more information, see [nginx-proxy](https://github.com/jwilder/nginx-proxy) with [letsencrypt-nginx-proxy-companion](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion), or [traefik](https://hub.docker.com/_/traefik/).

## SMTP configuration for notifications

BackupPC can send email notifications about the state of backups.
The container includes the MSMTP utility.
MSMTP relays all emails to an SMTP server that you supply.

There are two ways to configure it.

### Relay notifications to a local SMTP server

You can use an SMTP server on your host or on your local network.
You can also run an SMTP server in a container (for example, [namshi/smtp](https://github.com/namshi/docker-smtp)) on the same network as the BackupPC container.

The BackupPC container must reach the SMTP server at YOUR_SMTP_FQDN on port 25.
Before you create the BackupPC container, set these environment variables:
* `SMTP_HOST` (default: `mail.example.org`): set it to YOUR_SMTP_FQDN. MSMTP relays all BackupPC emails to this server.
* `SMTP_MAIL_DOMAIN` (optional, default: empty): set it to your domain.

We recommend that you set `SMTP_MAIL_DOMAIN`.
By default, BackupPC sends emails from `backuppc`, with no domain part.
Most SMTP servers refuse these emails.
With `SMTP_MAIL_DOMAIN`, MSMTP adds your domain to the sender address when BackupPC does not supply one.

```bash
docker run \
    --name backuppc \
    --publish 80:8080 \
    --env SMTP_HOST=smtp.my-domain.org \
    --env SMTP_MAIL_DOMAIN=my-domain.org \
    docker.io/adferrand/backuppc
```

### Advanced SMTP configuration

Some cases need a more complex configuration.
An example is an SMTP server that requires TLS and authentication, such as the Google SMTP server.
For these cases, you can use any configuration that MSMTP supports:
1. Write your own `msmtprc` configuration file.
2. Mount it on `/etc/msmtprc` in the container.

BackupPC then uses this configuration for all emails.
If `/etc/msmtprc` exists, the container ignores `SMTP_HOST` and `SMTP_MAIL_DOMAIN`.

To write the configuration, see the [MSMTP documentation](http://msmtp.sourceforge.net/doc/msmtp.html), in particular the [configuration examples](http://msmtp.sourceforge.net/doc/msmtp.html#Examples).

## Upgrading

To upgrade BackupPC in the container:
1. Pull the new image.
2. Create the container again.

At the first start, the container runs the BackupPC script `configure.pl`.
This script finds your existing configuration in `/etc/backuppc` and your existing pool in `/data/backuppc`.
It then makes the changes that the new BackupPC version requires.

### Move an existing BackupPC v3.x into the container

This procedure is almost the same as an upgrade.
At the first start, the container runs `configure.pl`.
Thus, you can move a BackupPC v3.x installation into the container and upgrade it to v4.x in one step.

This procedure uses this example installation of BackupPC v3.x on the host:
* The configuration is in `/etc/backuppc`.
* The pool is in `/var/lib/backuppc`.
* The home directory of the user that runs BackupPC (usually `backuppc`) is `/home/backuppc`.
* The log files are in `/var/log/backuppc`.

Do these steps:
1. Find the UID and GID of the `backuppc` user on the host.
2. If they are not 1000 and 1000, set `BACKUPPC_UUID` and `BACKUPPC_GUID` (see [POSIX rights](#posix-rights)).
3. Start a container. Mount the directories of your existing installation on the container volumes:

```bash
docker run \
    --name backuppc \
    --publish 80:8080 \
    --volume /etc/backuppc:/etc/backuppc \
    --volume /home/backuppc:/home/backuppc \
    --volume /var/lib/backuppc:/data/backuppc \
    --volume /var/log/backuppc:/data/backuppc/log \
    docker.io/adferrand/backuppc
```

The `configure.pl` script finds a v3.x configuration in `/etc/backuppc` and runs the necessary upgrade operations.
In particular, it enables the legacy v3.x pool, so that BackupPC v4.x can read it.

## Miscellaneous

### Hostname

By default, BackupPC uses the hostname of the container.
To change it, add `--hostname` to your `docker run` command:

```bash
docker run \
    --name backuppc \
    --hostname backuppc.example.org \
    --publish 80:8080 \
    docker.io/adferrand/backuppc
```

### Metrics

BackupPC gives metrics on a dedicated endpoint.
For example, if the URL of the web UI is `http://YOUR_SERVER_IP:8080`, use these URLs:
* JSON format: `http://YOUR_SERVER_IP:8080/BackupPC_Admin?action=metrics&format=json`
* RSS format: `http://YOUR_SERVER_IP:8080/BackupPC_Admin?action=metrics&format=rss`
* Prometheus format: `http://YOUR_SERVER_IP:8080/BackupPC_Admin?action=metrics&format=prometheus`

### Timezone

By default, the container uses the UTC timezone.
To change it, set the `TZ` environment variable to a tzdata timezone name:

```bash
# For Paris time (including daylight saving time)
docker run \
    --name backuppc \
    --publish 80:8080 \
    --env TZ=Europe/Paris \
    docker.io/adferrand/backuppc
```

On some host operating systems, you can use the timezone of the host instead.
Mount the host file `/etc/localtime` on `/etc/localtime` in the container:

```bash
docker run \
    --name backuppc \
    --publish 80:8080 \
    --volume /etc/localtime:/etc/localtime:ro \
    docker.io/adferrand/backuppc
```

### Shell access

For debugging and maintenance, you can start a shell in the running container:

```bash
docker exec -it backuppc /bin/sh
```

The shell includes the standard tools of Alpine Linux.

### Legacy version

The legacy BackupPC 3.x is available with the tag `3`, or with an exact version tag (for example, `3.3.2`).

```bash
docker run \
    --name backuppc \
    --publish 80:8080 \
    docker.io/adferrand/backuppc:3
```
