# Practical 6B – Securing MongoDB

## Aim

MongoDB by default may not enable access control in some setups, meaning any client can connect if the port is open. This practical hardens a MongoDB instance by implementing three security layers:

1. **Authentication** – Users must log in with credentials.
2. **Role-Based Access Control (RBAC)** – Users are assigned roles that define permitted actions on specific databases.
3. **TLS Encryption** – All traffic between client and server is encrypted in transit.

---

## Step 0 – Start MongoDB Without Auth (Initial Setup Only)

Start the MongoDB server manually, binding it to localhost only:

```bash
mongod --dbpath /data/db --bind_ip 127.0.0.1 --port 27017
```

- `--dbpath /data/db` — directory where MongoDB stores all data files.
- `--bind_ip 127.0.0.1` — restricts connections to localhost, preventing external access.
- `--port 27017` — the default MongoDB port.

![Starting mongod](./images/1.png)

Connect with `mongosh` to verify the server is running:

```bash
mongosh --host 127.0.0.1 --port 27017
```

![Connecting with mongosh](./images/2.png)

---

## Step 1 – Create the First Admin User

By default, MongoDB ships with **authentication disabled** — there are no built-in users. The first step is to create an admin user before enabling auth.

Inside `mongosh`:

```js
// Switch to the admin database
use admin;

// Create an admin user with full management roles
db.createUser({
  user: "rootAdmin",
  pwd: "rootStrongPwd",
  roles: [
    { role: "userAdminAnyDatabase", db: "admin" },
    { role: "dbAdminAnyDatabase",   db: "admin" },
    { role: "readWriteAnyDatabase", db: "admin" }
  ]
});
```

| Role | Purpose |
|------|---------|
| `userAdminAnyDatabase` | Create and manage users across all databases |
| `dbAdminAnyDatabase` | Administer (index, stats, repair) any database |
| `readWriteAnyDatabase` | Read and write data across all databases |

![Creating the admin user](./images/3.png)

Exit `mongosh`:

```bash
exit
```

![Exiting mongosh](./images/4.png)

---

## Step 2 – Enable Authentication in `mongod.conf`

### Locate `mongod.conf`

| OS | Typical location |
|----|-----------------|
| Linux | `/etc/mongod.conf` |
| macOS (Homebrew) | `/opt/homebrew/etc/mongod.conf` |
| Windows | `C:\Program Files\MongoDB\Server\<version>\bin\mongod.cfg` |

On this system the file was found at `/opt/homebrew/etc/mongod.conf`.

![Locating mongod.conf](./images/5.png)

### Enable RBAC

Add (or uncomment) the `authorization` key under the `security` section:

```yaml
security:
  authorization: "enabled"
```

![Editing mongod.conf](./images/6.png)

### Restart MongoDB

```bash
brew services restart mongodb-community
```

![Restarting MongoDB](./images/7.png)

From this point onwards, every connection requires valid credentials.

---

## Step 3 – Test Authentication

Connect as the admin user:

```bash
mongosh --host 127.0.0.1 --port 27017 \
  -u rootAdmin -p rootStrongPwd \
  --authenticationDatabase admin
```

![Authenticated connection](./images/8.png)

Switch to the `admin` database and verify the session:

```js
use admin;
```

![Switch to admin DB](./images/9.png)

```js
db.runCommand({ connectionStatus: 1 });
```

![Connection status](./images/10.png)

The `connectionStatus` response confirms the authenticated user and their assigned roles.

---

## Step 4 – Create Application Database, Role, and User (RBAC)

This step demonstrates **least-privilege access**: the application user can only perform specific operations on a specific collection.

### Create the `myapp` Database

```js
use myapp;
```

![Create myapp database](./images/11.png)

### Create a Custom Role and Application User

```js
// Create a role scoped to myapp.customers only
db.runCommand({
  createRole: "myAppRole",
  privileges: [
    {
      resource: { db: "myapp", collection: "customers" },
      actions: ["find", "insert", "update", "remove"]
    }
  ],
  roles: []  // no inherited roles
});

// Create the application user and assign the role
db.createUser({
  user: "appUser",
  pwd: "appStrongPwd",
  roles: [
    { role: "myAppRole", db: "myapp" }
  ]
});
```

![Creating role and user](./images/12.png)

### Test `appUser` Permissions

Log out and reconnect as `appUser`:

```bash
exit

mongosh --host 127.0.0.1 --port 27017 \
  -u appUser -p appStrongPwd \
  --authenticationDatabase myapp
```

![Login as appUser](./images/13.png)

```js
use myapp;
```

![Switch to myapp](./images/14.png)

![RBAC test result](./images/15.png)

`appUser` can read/write `myapp.customers` but has no access to any other collection or database — demonstrating RBAC in action.

---

## Step 5 – Enable TLS Encryption

TLS ensures that all data travelling between the MongoDB client and server is encrypted, preventing eavesdropping and man-in-the-middle attacks.

### Generate TLS Certificates

```bash
mkdir -p /etc/mongo/tls
cd /etc/mongo/tls
```

![Create TLS directory](./images/16.png)

```bash
# 1. Create a Certificate Authority (CA)
openssl genrsa -out ca.key 4096
openssl req -x509 -new -nodes -key ca.key -sha256 -days 365 \
  -out ca.pem \
  -subj "/C=BT/ST=Chukha/L=Phuntsholing/O=DBS302/OU=Lab/CN=mongo-lab-ca"

# 2. Generate the server key and a Certificate Signing Request (CSR)
openssl genrsa -out mongo.key 4096
openssl req -new -key mongo.key -out mongo.csr \
  -subj "/C=BT/ST=Chukha/L=Phuntsholing/O=DBS302/OU=Lab/CN=localhost"

# 3. Sign the server certificate with the CA
openssl x509 -req -in mongo.csr -CA ca.pem -CAkey ca.key -CAcreateserial \
  -out mongo.crt -days 365 -sha256

# 4. Bundle key + cert into a single PEM file for MongoDB
cat mongo.key mongo.crt > mongo.pem
```

> **Note:** The `CN=localhost` in the server CSR must match the hostname used when connecting. For IP-based connections (`127.0.0.1`), regenerate the certificate with a Subject Alternative Name (SAN) extension — see the troubleshooting section below.

![Generating TLS certificates](./images/17.png)

### Update `mongod.conf` for TLS

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1, ::1
  ipv6: true
  tls:
    mode: requireTLS
    certificateKeyFile: /etc/mongo/tls/mongo.pem
    CAFile: /etc/mongo/tls/ca.pem
    allowConnectionsWithoutCertificates: true  # relaxed for lab; set false in production

security:
  authorization: "enabled"
```

Restart MongoDB:

```bash
brew services restart mongodb-community
```

![Restart with TLS config](./images/18.png)

### Connect with TLS and Authentication

```bash
mongosh \
  --host 127.0.0.1 \
  --port 27017 \
  --tls \
  --tlsCAFile /etc/mongo/tls/ca.pem \
  -u appUser -p appStrongPwd \
  --authenticationDatabase myapp
```

A successful connection confirms that authentication and TLS are both working together.

---

## Troubleshooting

### `MongoNetworkError: connect ECONNREFUSED 127.0.0.1:27017`

MongoDB is not running. Start it and inspect the logs:

```bash
brew services start mongodb-community
cat /opt/homebrew/var/log/mongodb/mongo.log | tail -50
```

Common causes: missing TLS cert files, missing `dbPath` directory, or port already in use.

### `Hostname/IP does not match certificate's altnames`

The server certificate was issued for `CN=localhost` but the client is connecting via IP (`127.0.0.1`). Fix by regenerating the certificate with a SAN extension:

```bash
# Create an extension config
cat > /tmp/mongo-ext.cnf << EOF
[req]
req_extensions = v3_req
distinguished_name = req_distinguished_name
[req_distinguished_name]
[v3_req]
subjectAltName = @alt_names
[alt_names]
IP.1 = 127.0.0.1
IP.2 = ::1
DNS.1 = localhost
EOF

# Regenerate key and CSR
sudo openssl req -newkey rsa:2048 -nodes \
  -keyout /etc/mongo/tls/mongo.key \
  -out /etc/mongo/tls/mongo.csr \
  -subj "/CN=mongo-server" \
  -config /tmp/mongo-ext.cnf

# Sign with CA, embedding SANs
sudo openssl x509 -req \
  -in /etc/mongo/tls/mongo.csr \
  -CA /etc/mongo/tls/ca.pem \
  -CAkey /etc/mongo/tls/ca.key \
  -CAcreateserial \
  -out /etc/mongo/tls/mongo.crt \
  -days 365 \
  -extensions v3_req \
  -extfile /tmp/mongo-ext.cnf

# Rebuild the PEM bundle
sudo cat /etc/mongo/tls/mongo.crt /etc/mongo/tls/mongo.key \
  | sudo tee /etc/mongo/tls/mongo.pem

# Restart
brew services restart mongodb-community
```

### `Bootstrap failed: 5 Input/output error` (launchctl)

Run as root for a more detailed error message:

```bash
sudo brew services start mongodb-community
```

Then check cert file permissions and verify the `dbPath` directory exists:

```bash
ls -la /etc/mongo/tls/
ls /opt/homebrew/var/mongodb
```

---

## Security Summary

| Layer | Mechanism | Config Key |
|-------|-----------|------------|
| Authentication | Username + password required | `security.authorization: enabled` |
| Authorisation | Custom role scoped to one collection | `db.createRole` / `db.createUser` |
| Encryption in transit | TLS with CA-signed server certificate | `net.tls.mode: requireTLS` |
