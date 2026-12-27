---
exo__Asset_uid: 87d4eb6d-e0d6-5ba0-ab6a-fc2cd504a4e1
exo__Asset_createdAt: 2026-12-27T16:45:15
exo__Asset_updatedAt: 2026-12-27T21:54:17
exo__Instance_class:
  - "[[8c5af681-3413-4219-8636-0ac229d1b253]]"
exo__Asset_createdBy: "[[4ef3962d-b8a7-42b5-bd28-88ec846f1d13]]"
exo__Asset_label: "req(exo): NativeReadOAuthBootstrapV1"
aliases:
  - "req(exo): NativeReadOAuthBootstrapV1"
exo__Asset_isDefinedBy: "[[a64ca05b-ed45-4fbc-a8a9-54f9cfcf895c]]"
req__Requirement_section: "[[702bc34f-ebeb-4665-98c6-c673508afd99]]"
req__Requirement_status: "[[4bd932c2-2507-4a2d-b3f2-163e096bfa81|req__RequirementStatusApproved]]"
req__Requirement_priority: "[[2c58b8ec-8a68-463b-a694-dfe6afeb861b]]"
req__Requirement_bindingClass: "[[f8841786-64c2-42a9-8b45-2d33fd6be87c]]"
req__Requirement_shortName: NativeReadOAuthBootstrapV1
req__Requirement_covers: Opt-in native public-client authorization-code bootstrap, exact callback, issuer, realm/resource, PKCE/state, singleton read scope, no refresh or permission expansion; legacy unchanged
req__Requirement_refines:
  - "[[4153eb29-8cab-4a31-b516-0cc0b9e4727c]]"
  - "[[bea88451-7536-4a91-88b1-3c89cabf3d2c]]"
  - "[[2383dd12-be64-5434-b995-546613b30bff]]"
  - "[[d04b0449-30be-5a00-947b-36220a698572]]"
req__Requirement_approvedAt: 2026-12-27T16:53:39Z
---
# NativeReadOAuthBootstrapV1

## Job Story

When a native Exocortex client connects to an explicitly enabled authorized read realm, I want a real authorization-code exchange through the device's external authentication session, bound to a single approved public client, redirect, issuer, resource and read scope, so that I do not copy bearer tokens into the app and neither registration nor the app grants access to graph data.

## Statement

This adds a narrowly opted-in, access-token-only bootstrap to the existing OAuth and authorized-read requirements [[4153eb29-8cab-4a31-b516-0cc0b9e4727c]], [[bea88451-7536-4a91-88b1-3c89cabf3d2c]], [[2383dd12-be64-5434-b995-546613b30bff]] and [[d04b0449-30be-5a00-947b-36220a698572]]. It is a separate native client mode, not a change to public DCR or a new authorization system. The singleton protocol scope `exocortex.read.v1` bounds the requested protocol operations, never grants an owner, Profile, AssetSpace, View or data. Every use still requires the current authenticated owner, exact non-legacy resource and the current protected graph authorization projection. A client ID is public identification, not proof of app authenticity.

```gherkin
Feature: Opt-in native read-only OAuth bootstrap

  Scenario: Local administrator-defined native public client
    Given the legacy OAuth policy and DCR endpoints work as documented
    And one explicitly enabled non-legacy A1 read realm has a locally administrator-defined native public-client record outside served data
    And its exact callback URI, client ID, realm and read scope are pinned and validated by owner-only configuration
    And native client IDs occupy a disjoint namespace and do not collide with ordinary registered clients
    When a native client attempts authorization or a remote caller attempts registration
    Then only that configured public client may use its exact native callback and configured realm
    And registering a custom native callback through public DCR, arbitrary callback, alias, wildcard, other realm, duplicate/colliding ID, or malformed configuration is refused
    And no embedded client secret, client-supplied identity, grant inference or graph-data self-provisioning is used
    And absent opt-in leaves the original DCR allowlist, legacy and non-opted-in realm behavior unchanged

  Scenario: Explicit discovery and external native authentication
    Given the native app has an explicitly selected HTTPS MCP endpoint and expected public client/callback
    When the protected resource returns 401 and the client discovers its same-origin authorization server
    Then the exact resource, profile issuer and pinned authorization/token endpoints are confirmed
    And the enabled issuer advertises a versioned native-read bootstrap mode, its single read scope, S256, public client and issuer-response support
    And the protected-resource metadata and issuer metadata name that exact singleton scope
    And the versioned native mode specifies access-token-only even while the standard issuer grant list retains refresh for existing non-native clients
    And the client uses an external device authentication session for the existing passkey/TOTP owner sign-in
    And no credential is entered into the native app, embedded browser, metadata request or another origin
    And a missing/incompatible contract sends no native authorization or token request

  Scenario: Authorization and token binding
    Given one valid native public-client authorization attempt with independent fresh cryptographically random state and PKCE S256 verifier of at least 256 bits of entropy
    And the server requires exactly one client, redirect, resource, scope, state and S256 challenge before showing the sign-in page
    When the existing owner authentication succeeds for the configured realm
    Then the server revalidates its current native record and current owner admission, returns one short-lived code at the exact callback with state and issuer
    And the native client validates that exact callback, state and issuer before requesting an exchange with the original verifier, client, redirect, resource and exact read scope
    And the server validates those bindings, rejects duplicates, omissions, mismatches, expired/reused codes and non-S256 challenges before issuing a grant
    And a successful response returns only a short-lived Bearer access token, explicit exact resource and scope, and finite positive integer expiry not exceeding the existing access-token lifetime
    And no native refresh credential is generated, returned or accepted
    And the server records and enforces that native grant's client, owner, realm, mode, exact configured client-record revision and resource at use time
    And simultaneous presentations of one code can produce at most one grant, with atomic code consumption and no second issue
    And native refresh, wider/missing scope, cross-realm exchange, direct mutation and fallback to unrestricted legacy access are refused

  Scenario: Denial, cancellation, revocation and cleanup
    Given a native authorization or read is pending
    When the client cancels or disconnects, receives an invalid callback or token response, or the native client/owner grant is removed or the A1 policy changes
    Then cancellation before token exchange sends no token request
    And cancellation or disconnect during an already-sent exchange discards a late result without claiming the issuer did not issue a short-lived token
    And the app never retries or reuses a consumed callback
    And the server denies a removed/changed native client record or grant at code issue, exchange and every native access check
    And an in-flight obsolete A1 response is discarded before disclosure
    And a native grant remains invalid after the existing revoke-all watermark advances past issuance
    And a previously observed removal, invalid configuration or record-revision change cannot resurrect the prior grant when old configuration bytes reappear
    And invalid token, 401 or 403 does not cause a fallback or silent re-authorization
    And code, state, verifier, token and personal credential values are absent from logs and no real credential is used in disposable tests

  Scenario: Native bootstrap is ephemeral and downgrade fails closed
    Given the native client record is separate from the ordinary dynamic client registry
    And the short-lived native code and access-token hashes are held in a bounded, separate process-local registry, never ordinary persisted client/token records
    When this native-mode process restarts, its opt-in is disabled, or an older runtime is started using the same disposable persisted OAuth state
    Then every earlier native code and token is refused without translating or falling back to the legacy token store
    And the original non-native client, token and refresh records are unaffected
    And expiry, bounded registry capacity and replay/refusal do not issue an untracked token

  Scenario: Additive compatibility and actual entrypoint verification
    Given the exact current legacy DCR, code/refresh and authorized-read behavior
    When an opt-in native realm is exercised alongside existing public clients and two synthetic owners
    Then legacy sessions retain their existing redirect, grant, rotation and revocation behavior
    And any enabled issuer advertising issuer-response support returns its issuer on every valid authorization success/error redirect in that issuer without redirecting to an invalid URI
    And the same active A1 layout returns independently permitted graph rows while denied data and direct writes remain unavailable
    And the real HTTP OAuth route and native-client callback/exchange entrypoint prove positive and negative cases using only disposable identities and synthetic data
    And the external authentication session on a disposable simulator is verified before any release claim
```

## Non-goals and gate boundary

No dynamic native-client registration endpoint, arbitrary third-party OAuth provider, client-secret grant, password collection, graph permission grant, new owner identity/enrollment, refresh/rotation for the native bootstrap, persistence of native token, automatic reconnect, remote mutation, sync, app publication or production configuration. Existing legacy refresh and current authorization policy remain intact. The precise production app callback/namespace, device signing, trusted browser TLS, real device authentication, refresh/Keychain lifecycle and deployment remain later decisions. This requirement can be implemented and verified against one disposable configured native client/profile; no live login, access or trust-store changes are authorized.

For a private-use redirect, pin the complete URI chosen in a domain namespace controlled by the publisher, exact raw URI comparison (no loopback-port exception), no wildcard, userinfo, query, fragment or decoded path alias; an HTTPS associated-domain alternative is deferred. Standard metadata grant types continue describing existing public clients; the versioned native capability distinguishes access-token-only behavior per configured native client instead of falsely claiming refresh support for it. An explicit token-response resource confirmation is an Exocortex contract extension, not a claim that RFC 8707 mandates that response field. Source checks and implementation tests must establish issuer-response behavior and preserve existing legacy response contracts. Native-only metadata is absent from the legacy and non-opted-in issuer. An enabled issuer may add standards-compliant issuer-response data to existing callbacks; compatibility of old clients there is tested, not assumed. The authentication UI must not relax CSP, form-action, passkey origin, TOTP limits or trusted TLS to accommodate a custom scheme.

Security reference principles: [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252.html), [RFC 9207](https://www.rfc-editor.org/rfc/rfc9207.html), [RFC 8707](https://www.rfc-editor.org/rfc/rfc8707.html) and [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html).

## Technical approval provenance

Approved as a requirement-only, tactical implementation contract under the owner's explicitly delegated autonomous engineering mandate. Independent review of exact Proposed PR #13 head a917efa4a4c85c79dd736b9b9a7fbc43eb8f72f7 / blob c456f7950ea88ec1e7ae1f8a7cc6b7a0db5615c7 passed both Proposed-scope and technical acceptance/implementability; Proposed CI 52140366024 succeeded. No direct human approval identity is asserted. This approval does not grant an actual owner/client, change rights or callback configuration, authorize live OAuth/sign-in, system trust, Apple enrollment, installation, release or deployment, or establish implementation/verification/Active status. All acceptance criteria remain unchanged.
