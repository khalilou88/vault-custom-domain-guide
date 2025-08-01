# HashiCorp Vault with Custom Domain Setup

This guide shows how to configure HashiCorp Vault to use a custom domain name (`vault.example.com`) instead of localhost, with TLS enabled for secure connections.

## Prerequisites

- Docker and Docker Compose installed
- Basic understanding of Docker containers
- Administrative access to modify system hosts file

## Docker Compose Configuration

Create a `docker-compose.yml` file with the following configuration:

```yaml
services:
  vault:
    image: hashicorp/vault:1.15
    container_name: vault-server
    ports:
      - "8200:8200"
    environment:
      VAULT_DEV_ROOT_TOKEN_ID: myroot
      VAULT_DEV_LISTEN_ADDRESS: 0.0.0.0:8200
      VAULT_ADDR: https://vault.example.com:8200
      VAULT_DEV_TLS: 1
    cap_add:
      - IPC_LOCK
    volumes:
      - ./vault-data:/vault/data
      - ./certs:/vault/certs
    command: >
      sh -c "
      vault server -dev -dev-root-token-id=myroot -dev-listen-address=0.0.0.0:8200 -dev-tls
      "
```

## Setup Steps

### 1. Configure Local DNS Resolution

Add the custom domain to your system's hosts file to resolve locally.

**Linux/macOS:**
```bash
echo "127.0.0.1 vault.example.com" | sudo tee -a /etc/hosts
```

**Windows:**
1. Open `C:\Windows\System32\drivers\etc\hosts` as Administrator
2. Add this line:
```
127.0.0.1 vault.example.com
```

### 2. Generate TLS Certificate

Create a self-signed certificate for the custom domain:

```bash
# Create certificates directory
mkdir -p certs

# Generate self-signed certificate
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/vault.key \
  -out certs/vault.crt \
  -subj "/CN=vault.example.com"
```

### 3. Start Vault Service

Launch the Vault container using Docker Compose:

```bash
docker compose up -d
```

### 4. Verify Installation

Check that Vault is running and accessible:

```bash
# Check container status
docker compose ps

# Test connectivity
curl -k https://vault.example.com:8200/v1/sys/health
```

## Accessing Vault

Once running, you can access Vault at:
- **Web UI:** https://vault.example.com:8200
- **API Endpoint:** https://vault.example.com:8200/v1/

**Default credentials:**
- Root Token: `myroot`

## Configuration Details

### Key Environment Variables

- `VAULT_ADDR`: Sets the Vault server address to use the custom domain
- `VAULT_DEV_TLS`: Enables TLS in development mode
- `VAULT_DEV_ROOT_TOKEN_ID`: Sets a predictable root token for development

### Volume Mounts

- `./vault-data`: Persists Vault data between container restarts
- `./certs`: Contains TLS certificates for secure connections

### Security Considerations

This configuration is designed for development and testing purposes. For production use:

1. Use proper CA-signed certificates instead of self-signed
2. Configure Vault with a proper configuration file
3. Use external storage backend (not dev mode)
4. Implement proper secret management for tokens
5. Configure appropriate network security

## Troubleshooting

### Common Issues

**Certificate Warnings:**
- Browsers will show security warnings for self-signed certificates
- Use the `-k` flag with curl to skip certificate verification during testing

**Connection Refused:**
- Verify the hosts file entry is correct
- Check that Docker container is running: `docker compose ps`
- Ensure port 8200 is not blocked by firewall

**TLS Handshake Errors:**
- Verify certificate was generated correctly
- Check that certificate CN matches the domain name

## Cleanup

To stop and remove the Vault service:

```bash
# Stop services
docker compose down

# Remove volumes (optional)
docker compose down -v

# Remove hosts file entry
sudo sed -i '/vault.example.com/d' /etc/hosts
```

## Next Steps

- Configure Vault policies and authentication methods
- Set up proper secret engines for your use case
- Integrate with your applications using the Vault API
- Consider using Vault in production mode with proper storage backends