# Local Staging Lab: Automated MySQL Backup Validation

A local Docker environment for testing and validating a database backup automation script offline, before running it against production.

This project covers network isolation, passwordless SSH authentication, manual service management in containers without systemd, and a Bash backup script that streams data over SSH.

## Architecture

Two isolated Ubuntu containers on a private Docker network. No ports are published to the host, so the setup resembles a private VPC subnet — the database is not reachable from outside the network.

```
                        Private Docker Network
        ┌───────────────────────────────────────────────┐
        │                                                 │
        │   ┌──────────────┐   SSH (key auth)  ┌────────────────┐
        │   │  db-client   │ ─────────────────> │   db-server    │
        │   │  (control)   │                     │  (MySQL host)  │
        │   └──────────────┘                     └────────────────┘
        │                                                 │
        └───────────────────────────────────────────────┘
```

## Setup

### 1. Create the network

```bash
docker network create backup-net
```

### 2. Set up the database server

Launch the server container and start MySQL manually — standard containers don't run systemd, so there's no `systemctl`.

```bash
docker run -d --name db-server --network backup-net ubuntu:latest sleep infinity
docker exec -it db-server bash

apt update && apt install -y mysql-server
mkdir -p /var/run/mysqld && chown mysql:mysql /var/run/mysqld
mysqld --user=mysql &
```

Seed some test data:

```sql
mysql
CREATE DATABASE company_db;
USE company_db;
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50));
INSERT INTO users (name) VALUES ('Alice'), ('Bob');
exit;
```

### 3. Start SSH on the server

```bash
apt install -y openssh-server
mkdir -p /var/run/sshd
/usr/sbin/sshd
exit
```

### 4. Set up the client and generate keys

```bash
docker run -d --name db-client --network backup-net ubuntu:latest sleep infinity
docker exec -it db-client bash

apt update && apt install -y openssh-client mysql-client nano
ssh-keygen -t ed25519 -C "backup-script-key"
cat ~/.ssh/id_ed25519.pub
```

Keys are generated under `/root/.ssh/` since Docker exec logs you in as root by default.

### 5. Authorize the client's key on the server

From a second terminal:

```bash
docker exec -it db-server bash

mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo 'PASTE_YOUR_COPIED_KEY_STRING_HERE' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
exit
```

Verify passwordless login from `db-client`:

```bash
ssh root@db-server
```

## Backup Script

Create `/root/backup.sh` on `db-client`:

```bash
#!/bin/bash

# Configuration
SERVER="db-server"
DB="company_db"
USER="root"
PASS=""   # leave blank for passwordless / auth_socket auth

FILE="backup_$(date +%F_%H%M%S).sql"

echo "=== Starting Backup ==="

ssh root@${SERVER} "mysqldump -u ${USER} -p'${PASS}' ${DB}" > /root/${FILE}

if [ -s "/root/${FILE}" ]; then
    echo "Success: saved as /root/${FILE}"
else
    echo "Error: backup failed."
    exit 1
fi
```

Run it:

```bash
chmod +x backup.sh
./backup.sh
```

## Notes

- **Isolation**: testing in containers means bugs and misconfigurations can't touch a real database.
- **No disk footprint on the server**: `mysqldump` output streams over SSH straight to the client via stdout redirection — nothing is written to the server's disk.
- **Credential handling**: ED25519 key auth removes the need for hardcoded passwords in the script.
