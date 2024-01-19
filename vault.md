# vault agent

The config:

```
vault {
    address = "https://vault.endpoint.tld"
    client_cert = "your.pem"
    client_key  = "your.key"
    reload = true
}

auto_auth {
    method "cert" {
        name = "agent"
    }
}

listener "tcp" {
   address     = "127.0.0.1:8100"
   tls_disable = true
}

api_proxy {
    use_auto_auth_token = "force"
}
```
Run the agent:

    vault agent -config=agent-config.hcl


# Vault policy

```
path "auth/approle/role/permesi/secret-id" {
  capabilities = ["update"]
}
```

# vault auth cert

If using Terraform this is the config:

```
resource "vault_auth_backend" "cert" {
  type        = "cert"

  tune {
    max_lease_ttl = "17520h" # 3 years
  }
}

resource "vault_cert_auth_backend_role" "cert" {
  backend        = vault_auth_backend.cert.path
  name           = "agent"
  certificate    = file("${path.module}/certs/ca.crt")
  token_ttl      = 3600
  token_policies = ["agent"]
}
```

# Get a secret-id:

    curl -s -X POST 0:8100/v1/auth/approle/role/permesi/secret-id | jq ".data.secret_id"
