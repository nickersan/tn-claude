## 1. tn-auth-service
- [ ] 1.1 `revoke-tokens` takes an optional `clientId`; a refresh token whose `client_id` claim differs, or is absent, is rejected and ends nothing ("Another client cannot revoke a client's session", "A client revokes its own session", and the existing revoke scenarios unchanged without `clientId`)
- [ ] 1.2 `authorizationRequestRef` on every log line that names an authorization request, never the id ("A request is followed in the logs by fingerprint")
- [ ] 1.3 Contract tests for revoking with a matching client and with another client, unambiguous against the existing revoke stubs; unit and integration tests; minor release

## 2. Catalog and archive
- [ ] 2.1 `catalog.yaml`: tn-auth-service summary updated on release; `requested_changes` entry removed when archived
