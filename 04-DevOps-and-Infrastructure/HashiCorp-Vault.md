# HashiCorp Vault

Secrets management, authentication methods, key management and the HTTP API. Application-side integration is in [Spring Vault](../02-Spring-Ecosystem/Spring-Vault.md).

## Official documentation

- [Vault API documentation](https://developer.hashicorp.com/vault/api-docs) - every endpoint, including auth and secrets engines.
- [Authentication methods](https://developer.hashicorp.com/vault/docs/auth) - token, AppRole, UserPass, Kubernetes, LDAP, OIDC.
- [Key Management secrets engine](https://developer.hashicorp.com/vault/docs/secrets/key-management)
- [Getting started with the APIs](https://developer.hashicorp.com/vault/tutorials/getting-started/getting-started-apis#accessing-secrets-via-the-rest-apis) - reading and writing secrets with curl.

## Troubleshooting and discussions

- [Export a key from one Vault and import it into another](https://stackoverflow.com/questions/60932147/hashicorp-vault-export-key-from-one-vault-import-into-another-vault) - key export/import rather than copying storage.
