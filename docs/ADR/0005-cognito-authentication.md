# ADR-0005: Amazon Cognito for authentication

| Field | Value |
|---|---|
| Status | **Accepted** |
| Date | 2026-12-09 |
| Deciders | ChamathDilshanC |
| Implementation | Backend validation and Terraform user pool implemented; not yet run against a real pool |

## Context

The API needs verifiable tokens. The candidates in the first design were Auth.js, Clerk and Cognito.

## Decision

Use Amazon Cognito with a public web client and the authorization code flow with PKCE. The backend is a standard OAuth2 resource server that accepts access tokens and checks `client_id` (Cognito access tokens carry no `aud`) or `aud`.

## Alternatives considered

| Alternative | Trade-off |
|---|---|
| Clerk | Fastest UI integration; another vendor and bill, user data outside AWS. |
| Auth.js | Free and flexible, but the frontend would have to issue backend-verifiable tokens and we would own that key management. |

## Consequences

- Managed by the same Terraform and IAM as the rest of the system.
- The backend depends only on OIDC, so another provider needs configuration, not code.
- The frontend must implement the PKCE flow (or use a library).
- Cognito's built-in email sender has a low daily limit; SES is needed before a public launch.
