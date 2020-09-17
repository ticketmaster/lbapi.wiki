# Deployment Walk-through
The following walk-through explains how to run the lbAPI. 

## Compiling Source
- Clone this project
- If you are running Windows or Linux and have the Go libraries installed, you can run `go build .` inside of the project. This will create the lbapi binary.
- If you are running MacOS or Linux and have the `build-essentials` and Go libraries installed, you can run `make build-all`. All binaries will be saved inside of `./target`
- If you are running Docker, you can use the Dockerfile located under the root of this project. There is also a `docker-compose.yml` file if you want to run that instead.

## Environment Configuration

### Application Ports (These ports can be re-mapped, using Docker)
- TCP 8080 HTTP
- TCP 8443 HTTPS (optional)

### Files and Directories
- lbAPI requires an `etc` directory inside of the same directory where the binary is located.
- Inside of `etc`, the user must configure six files:
 - [config.toml](https://github.com/ticketmaster/lbapi/blob/master/etc/_config.toml) (required)
 - [authentication.yaml](https://github.com/ticketmaster/lbapi/blob/master/etc/_authentication.yaml) (required)
 - sign.key (required for LDAP and set in authentication.yaml)
 - sign.crt (required for LDAP and set in authentication.yaml)
 - lbm.key (required for HTTPS, and set in config.toml or ENV)
 - lbm.crt (required for HTTPS, and set in config.toml or ENV)

### Back-end Database
The back-end database is Postgres. All routes interact with the database in one form or another. Users can configure the database client by populating the [Database] fields inside of `config.toml`.

> The database is meant to be *ephemeral*, and can dynamically be populated using the `source` API route. The only risk of data loss are the `recycle` and `status` tables. If a VIP is migrated, a status record is created, noting that it was migrated. If the database suffers a catastrophic loss or is re-created, that "migrated" status is lost, and it reverts to "deployed" if the VIP still lives on the load balancer. This will not change the actual "state" of the VIP, but how it's tracked at the API level.

The database must be present before running the binary. To quick start, you can use the following docker-compose.yaml file to create the database instance. Please note that this requires a custom docker network.

```
version: '3.3'
services:
  db:
    image: postgres
    restart: always
    environment:
      POSTGRES_DATABASE: lbmanagement
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: "MYSUPERSECRETPASSWORD"
    ports:
    - "5432:5432"
    volumes:
    - data:/var/lib/postgresql/data
networks:
  default:
    external:
      name: lbapi-net
volumes:
  data: {}

```

### Infoblox Integration
This is an optional setting within `config.toml`. Infoblox is a network appliance that serves DNS, IPAM, DHCP, NTP services. The lbAPI was written to interact with Infoblox, allowing users to dynamically assign IPs and set DNS records for VIPs.

### Git Integration
This is an optional setting within `config.toml`. This feature serves as a backup repository for vip changes. 

### Environmental Variables
The API supports both environmental variables and static config (.toml). Environmental variables are defined inside of [config.config.go](https://github.com/ticketmaster/lbapi/blob/master/config/config.go). The logic first checks to see if `./etc/config.toml` exists. If this file is missing, it will fallback and check to see if the environmental variables are set.

### Start Up

