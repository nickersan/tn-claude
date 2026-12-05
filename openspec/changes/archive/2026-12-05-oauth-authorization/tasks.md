## 1. tn-service
- [x] 1.1 Verifier factory from properties: issuer, `jwks-uri`, `public-key` or discovery from the issuer's metadata; key set cached, refetched on an unknown `kid` at most every 30 seconds ("A verifier from the issuer's metadata", "A rotated key is picked up", "A verifier from a pasted key")
- [x] 1.2 Accepted audiences; `token_use` checked only when present ("A token for another audience is not accepted", "No audiences configured, none checked", "A token without token_use is a standard access token", "A refresh token is not accepted")
- [x] 1.3 `claims(token)`: member from the configured claim, roles from the configured claim, scopes from `scope` or `scp`, client id from `client_id`/`azp`/`cid`, audiences; `user.id` baggage from the member claim ("Scopes from a string", "Scopes from a list", "The client from azp", "A token from a project's own sign-in", "Roles from another claim")
- [x] 1.4 Existing constructor and methods unchanged; unit and integration tests; minor release

## 2. tn-auth-service
- [x] 2.1 Migration: nullable `client_id`, `scopes`, `audience` on `session`; `authorization_request` and `authorization_code` tables; expired rows removed with expired sessions; migration test on existing sessions
- [x] 2.2 `kid` on every token and the JWKS at `/v1/keys` ("A token's key is in the published set")
- [x] 2.3 `generate-tokens` takes optional `audience` and `client_id`, carried through refresh ("An audience and client id are carried through refresh", "Nothing new asked, nothing new issued", "A caller cannot influence any claim beyond the subject and roles", now with audience and client id)
- [x] 2.4 Client metadata resolution: HTTPS, address checks then connect by resolved address, no redirects, timeout, size limit, cache, plain-HTTP hosts setting ("A document that names another client is refused", "A client on a private address is not fetched", "A redirect is not followed", "A client id that is not HTTPS is refused")
- [x] 2.5 `start-authorization` ("An unlisted redirect URI is refused", "A loopback redirect on another port is accepted", "A plain or missing challenge is refused")
- [x] 2.6 `approve-authorization` (naming the approving session by refresh token) and `deny-authorization` ("Approving more than was asked is refused", "A request is approved once", "An expired request cannot be approved", "Approving names a session of another subject")
- [x] 2.6a `session.approved_by`; `revoke` ends the session and the client sessions it approved, in one transaction ("Revoking a session ends the clients it approved", "An expired approving session leaves its client alone", and the existing revoke scenarios)
- [x] 2.7 `exchange-code` ("A wrong verifier is refused", "Another client's code is refused", "A reused code ends its session", "An expired code is refused", "A client's tokens say who and what")
- [x] 2.8 Refresh with an optional `client_id` that must match ("Another client cannot refresh"); `list-clients` and `revoke-client` ("A connected client is listed", "Revoking a client stops its refresh", "Ending other sessions ends client sessions")
- [x] 2.9 Contract tests (Spring Cloud Contract) for every new and changed action, unambiguous stubs; structured logs with no token, code or verifier unmasked; minor release

## 3. Catalog and archive
- [x] 3.1 `catalog.yaml`: tn-auth-service and tn-service summaries updated on release; `requested_changes` entries removed when archived
- [x] 3.2 Archive: apply the deltas to `tn-auth-service` and `tn-service` and distil per the archive guidance (the Purpose of tn-auth-service grows from "mints for a subject" to "and the authorization-code mechanics a project's BFF composes")
