---
stand_alone: true
ipr: trust200902
cat: std
submissiontype: IETF
area: Security
wg: OAuth Working Group

docname: draft-chen-oauth-agent-intent-token-05

title: The Intent Token - A Credential for Delegated User Intent
abbrev: Intent Token
lang: en
kw:
  - OAuth
  - Intent
  - Agent
  - AI
  - Authorization
  - Token Exchange

author:
- name: Meiling Chen
  org: China Mobile
  city: BeiJing
  country: China
  email: chenmeiling@chinamobile.com
- name: Li Su
  org: China Mobile
  city: BeiJing
  country: China
  email: suli@chinamobile.com
- name: Peter Chunchi Liu
  org: Huawei
  country: China
  email: liuchunchi@huawei.com
- name: Blake Morrison
  email: blake@truealter.com

normative:
  RFC2119:
  RFC6749:
  RFC7519:
  RFC7800:
  RFC8174:
  RFC8414:
  RFC8693:
  RFC9126:
  RFC9396:
  RFC9449:

informative:
  RFC7009:
  RFC8705:
  RFC9068:
  I-D.ietf-oauth-status-list:
  draft-chen-oauth-agent-authz-use-cases-05:
    author:
      - name: Meiling Chen
      - name: Li Su
      - name: Peter Chunchi Liu
    title: Agent Authorization use cases and gap analysis
    seriesinfo:
      Internet-Draft: draft-chen-oauth-agent-authz-use-cases-05
    date: October 2026
    work-in-progress: true
  OpenID.Core:
    title: "OpenID Connect Core 1.0 incorporating errata set 2"
    author:
      - ins: N. Sakimura
        org: NAT
      - ins: J. Bradley
        org: Ping Identity
      - ins: M. Jones
        org: Microsoft
      - ins: B. de Medeiros
        org: Google
      - ins: C. Mortimore
        org: Salesforce
    date: 2023-12-15
    target: https://openid.net/specs/openid-connect-core-1_0.html
  WebAuthn:
    title: "Web Authentication: An API for accessing Public Key Credentials Level 2"
    author:
      - ins: J. Hodges
      - ins: J.C. Jones
      - ins: M. Jones
      - ins: A. Kumar
      - ins: E. Lundberg
    date: 2021-04-08
    target: https://www.w3.org/TR/webauthn-2/
  I-D.cadena-oauth-task-basis:
    title: The task_basis JWT Claim
    seriesinfo:
      Internet-Draft: draft-cadena-oauth-task-basis
    work-in-progress: true
  OpenID.CIBA:
    title: "OpenID Connect Client-Initiated Backchannel Authentication Flow - Core 1.0"
    author:
      - ins: OpenID Foundation
    date: 2021-09
    target: "https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0-final.html"

--- abstract

Autonomous AI agents translate high-level natural-language instructions into
multi-step chains of downstream API invocations. Traditional OAuth 2.0 binds
access tokens to static scopes or resource parameters known at consent time,
leaving a semantic gap when an agent determines exact execution parameters at
runtime.

This document defines the Intent Token (`intent+jwt`): a cryptographically
signed, sender-constrained JWT that captures a user-approved authorization
bound, a host-attested user instruction, or a device-attested user
instruction, together with an upper-bound authorization envelope and optional
step-up action triggers. An Intent Token is never presented directly to a
Resource Server. It is consumed by an Authorization Server or a Policy
Decision Point via OAuth 2.0 Token Exchange (RFC 8693), optionally accompanied
by an Agent Delegation Proof (ADP), to obtain short-lived, narrowly scoped
Downstream Access Tokens. This document also defines how an Intent Token may
be submitted via Pushed Authorization Requests (RFC 9126) to establish or
advance a stateful authorization workflow.

--- middle

# Introduction

In agentic computing environments, an end user delegates a goal-oriented task
to an AI agent using natural language (e.g., "Book me a flight to Tokyo next
Tuesday under $1,200 and reserve a hotel near the venue"). Unlike traditional
web or mobile applications whose API calls are deterministic at the moment of
user interaction, an AI agent plans dynamically, discovers tools at runtime,
delegates sub-tasks to specialized execution agents, and executes multiple API
calls across potentially distinct Resource Servers (RSs).

Applying standard OAuth 2.0 {{RFC6749}} flows directly to autonomous agents
introduces three recurring problems: over-privileged long-lived tokens;
consent fatigue versus deferred specificity; and loss of provenance across
sub-agents. A detailed gap analysis is provided in {{app-gap}}.

This document addresses these gaps by decoupling **Intent Capture** from
**Runtime Execution Authorization**. It defines the **Intent Token**
(`intent+jwt`), a structured, sender-constrained JWT {{RFC7519}} that binds:

* the originating user identity and enterprise policy context;
* a structured representation of the user's intent and its provenance level;
* a deterministic upper-bound authorization envelope expressed using Rich
  Authorization Requests (RAR) {{RFC9396}}, including optional declarations of
  sensitive actions requiring dynamic return-to-user confirmation; and
* Proof-of-Possession (PoP) key material {{RFC7800}} binding the token to the
  authorized OAuth client or Agent Proxy.

An Intent Token is **never** presented directly to a Resource Server as a
bearer credential. Resource Servers remain agnostic to Intent Tokens and
continue to validate standard OAuth 2.0 access tokens (e.g., {{RFC9068}}).
Instead, the Intent Token is consumed by an Authorization Server (AS) or a
trusted execution-layer Policy Decision Point (PDP) to mint narrow,
short-lived Downstream Access Tokens (DATs) via {{RFC8693}}, optionally
narrowed further by a client-signed Agent Delegation Proof (ADP), or as
cryptographic input to a stateful authorization session initiated via
{{RFC9126}}.

## Scope

This document defines:

1. the JOSE header and JWT claims of the Intent Token (`intent+jwt`);
2. the consumption patterns using OAuth 2.0 Token Exchange {{RFC8693}} and
   Pushed Authorization Requests {{RFC9126}} to obtain Downstream Access
   Tokens or to establish a stateful authorization session;
3. normative validation rules for an AS or PDP receiving an Intent Token;
4. requirements for Downstream Access Tokens derived from an Intent Token;
5. IANA registrations for the Intent Token token type and media type.

This document does **not** define agent identity, agent discovery, a complete
step-up confirmation protocol stack, or a complete multi-agent delegation
framework. The optional Agent Delegation Proof (ADP), the full return-to-user
step-up flow, stateful cumulative ledger requirements and deployment options,
cross-domain subject mapping, and the `device_attested_instruction` extension
are specified in appendices or are left to separate documents. {{app-arch}}
provides the complete architectural context for readers who need it.

## Requirements Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in BCP 14 {{RFC2119}} {{RFC8174}}
when, and only when, they appear in all capitals, as shown here.

## Terminology

Intent Token (`IntentT`):
: A cryptographically signed, sender-constrained JWT (`typ: "intent+jwt"`)
  representing a bounded user mandate or attested user instruction for an
  agentic task. It serves as an authorization input artifact to an AS or PDP,
  never as a resource access token.

Intent Issuer:
: The party that mints and signs an Intent Token. Depending on deployment
  topology, this is either an Authorization Server (after authenticating the
  user and obtaining consent) or a trusted Conversational Host / Orchestrator
  attesting to the user's raw instruction.

Agent Proxy (Client):
: An OAuth 2.0 client component that holds the primary Proof-of-Possession
  private key bound to the Intent Token and manages user/AS interaction in the
  Intent Layer. In single-agent deployments, the Agent Proxy and Execution
  Agent are co-located as a single logical OAuth client.

Execution Agent:
: The runtime autonomous software entity that plans tool invocations, requests
  Downstream Access Tokens from a PDP/AS, and invokes Resource Servers.

Policy Decision Point (PDP):
: The logical or standalone authorization component in the Execution Layer
  that validates Intent Tokens (and optional ADPs), checks token revocation
  status, enforces policy and cumulative state bounds, coordinates step-up user
  confirmation when required, and issues Downstream Access Tokens. The PDP MAY
  be co-located within the Authorization Server or deployed as a dedicated
  token-issuing enforcement component trusted by the Resource Server.

Downstream Access Token (DAT):
: A short-lived, narrowly scoped OAuth 2.0 access token issued by an AS or PDP
  for a specific Resource Server invocation after validating an Intent Token.

Approval Context:
: Metadata within an Intent Token indicating whether the user explicitly
  approved the bounded authorization envelope at a trusted Authorization
  Server UI (`explicit_consent_ui`), merely submitted a natural-language
  prompt captured by an upstream host (`attested_instruction`), or produced a
  verifiable user-side approval artifact from a device-held trust root
  (`device_attested_instruction`).

Upper-Bound Envelope:
: The maximum permissible set of resources, actions, quantitative limits, and
  temporal constraints defined in the Intent Token's `authorization_details`
  claim, from which all Downstream Access Tokens MUST be strictly derived.

Agent Delegation Proof (ADP):
: An OPTIONAL, client-signed, sender-constrained JWT (`typ: "adp+jwt"`) minted
  locally by an Agent Proxy to delegate a strictly narrowed subset of the
  Intent Token's authorization envelope to a specific Execution Agent's key.
  The ADP format and validation rules are specified in {{app-adp}}.

# Intent Token Format

## JOSE Header

An Intent Token MUST be a JSON Web Token {{RFC7519}} signed using JSON Web
Signature (JWS).

* `typ`: MUST be `"intent+jwt"` (or `"application/intent+jwt"`). Explicit
  typing prevents cross-JWT confusion attacks with standard OAuth access
  tokens (`at+jwt`) or ID Tokens.
* `alg`: MUST be an asymmetric digital signature algorithm (e.g., `ES256`,
  `EdDSA`). Symmetric algorithms (`HS256`) MUST NOT be used, and `"none"` MUST
  be rejected.
* `kid`: SHOULD be present to identify the Intent Issuer's public key
  published via {{RFC8414}} `jwks_uri`.

## JWT Payload Claims

An Intent Token payload MUST contain the following standard and
intent-specific claims:

* `iss` (REQUIRED): URI identifying the Intent Issuer (Authorization Server or
  trusted Conversational Host).
* `sub` (REQUIRED): Identifier of the End User on whose behalf the agent acts,
  scoped to the `iss` namespace.
* `aud` (REQUIRED): Identifier(s) of the Authorization Server(s) or Policy
  Decision Point(s) authorized to consume this Intent Token. A Resource Server
  URI MUST NOT appear as the sole `aud` of an Intent Token.
* `iat` (REQUIRED): NumericDate of issuance.
* `exp` (REQUIRED): NumericDate of expiration. The lifetime of an Intent Token
  MUST be bounded to the expected duration of the task, and deployments MUST
  publish a maximum Intent Token lifetime. The AS/PDP MUST reject any Intent
  Token whose `exp` exceeds that published maximum. The published maximum
  SHOULD be recorded alongside the mandate so that the freshness of a mandate
  can be assessed after the fact.
* `jti` (REQUIRED): Unique identifier for this specific Intent Token instance.
* `client_id` (REQUIRED): OAuth 2.0 client identifier of the Agent Proxy /
  client to which this token is issued.
* `cnf` (REQUIRED): Confirmation claim {{RFC7800}} binding the Intent Token to
  the Agent Proxy's Proof-of-Possession key (e.g., `jkt` for DPoP {{RFC9449}}
  or `x5t#S256` for mTLS {{RFC8705}}). Bearer Intent Tokens MUST NOT be issued
  or accepted.
* `status` (OPTIONAL): Status reference object as defined in
  {{I-D.ietf-oauth-status-list}}, enabling standalone PDPs to check real-time
  revocation status of the Intent Token without synchronous introspection to
  the upstream AS.
* `intent` (REQUIRED): A JSON object capturing provenance and task context:
  * `intent_id` (REQUIRED): Globally unique identifier representing the
    logical user mandate. If an Intent Token is refreshed or re-issued within
    the same task, `intent_id` MUST remain invariant so the AS/PDP can track
    cumulative state across token instances.
  * `approval_context` (REQUIRED): String indicating the provenance of user
    agreement. Defined values in this specification are:
    * `"explicit_consent_ui"`: The End User authenticated with the Intent
      Issuer (AS) and explicitly approved the `authorization_details`
      upper-bound envelope via a trusted user interface unaffected by the
      agent's LLM context.
    * `"attested_instruction"`: A trusted upstream Host attests that the End
      User submitted the instruction referenced by `display_summary` /
      `prompt_hash`, without having obtained interactive OAuth consent for the
      derived permissions.
    * `"device_attested_instruction"`: A verifiable user-side approval
      artifact originating from a device-held trust root confirms the user's
      intent. The detailed data structures, cryptographic mechanics, and
      privacy requirements for this mode are deferred to {{app-device}} and to
      a separate dedicated extension profile. An AS/PDP that does not implement
      that extension profile does not support this value.
  * `interaction_mode` (OPTIONAL): String indicating whether the End User is
    expected to be present while the task runs. Defined values are
    `"synchronous"` and `"asynchronous"`. When absent, the AS MUST treat the
    task as `"asynchronous"`.
  * `display_summary` (RECOMMENDED): Concise, human-readable summary of the
    task presented to or provided by the user.
  * `prompt_hash` (OPTIONAL): Base64url-encoded SHA-256 digest of the canonical
    originating user prompt, used for forensic auditability and tamper
    detection.
* `authorization_details` (REQUIRED): A JSON array conforming to Rich
  Authorization Requests {{RFC9396}} that defines the **Upper-Bound Envelope**
  permitted for this intent. In addition to standard RAR fields (`type`,
  `locations`, `actions`, and domain-specific limits such as `max_amount` per
  request and `cumulative_max_amount` cumulative per `intent_id`), an
  authorization details object MAY contain:
  * `return_to_user_actions` (OPTIONAL): An array of action strings or
    structured condition objects specifying high-sensitivity operations within
    the approved envelope that MUST NOT be granted a Downstream Access Token
    silently, and instead require runtime step-up user confirmation at the
    moment of execution. The detailed step-up flow is specified in
    {{app-step-up}}.

### Non-Normative Intent Token Example

~~~json
{
  "iss": "https://as.example.com",
  "sub": "user-98342",
  "aud": [
    "https://as.example.com/token",
    "https://pdp.travel-enterprise.example/token"
  ],
  "iat": 1774396800,
  "exp": 1774400400,
  "jti": "it-8f92a1c4-001",
  "client_id": "agent-proxy-v2",
  "cnf": {
    "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I"
  },
  "status": {
    "status_list": {
      "idx": 412,
      "uri": "https://as.example.com/statuslists/intents-1"
    }
  },
  "intent": {
    "intent_id": "mandate-550e8400-e29b-41d4",
    "approval_context": "explicit_consent_ui",
    "display_summary": "Book round-trip flight to NRT and hotel <= 2000 USD total",
    "prompt_hash": "n4bQgYhMfWWaL-qgxVrQFaO_TxsrC4Is0V1sFbDwCgg"
  },
  "authorization_details": [
    {
      "type": "https://schema.example.org/agent/travel_booking",
      "locations": [
        "https://api.airlines.example.com",
        "https://api.hotels.example.com"
      ],
      "actions": ["search", "hold_reservation", "confirm_purchase", "cancel"],
      "destination": "TYO",
      "cumulative_max_amount": {
        "currency": "USD",
        "amount": "2000.00"
      },
      "return_to_user_actions": ["confirm_purchase", "cancel"]
    }
  ]
}
~~~
{: #fig-example title="Example Decoded Intent Token Payload"}

# Obtaining an Intent Token

To request an Intent Token, the Agent Proxy SHOULD submit a Pushed
Authorization Request {{RFC9126}} to the AS carrying:

1. `authorization_details`: proposed upper-bound RAR object(s) derived from
   the user's task;
2. Proof-of-Possession binding (e.g., a DPoP proof header {{RFC9449}}
   establishing the key thumbprint to be placed in `cnf`); and
3. standard OAuth parameters (`client_id`, `response_type`, etc.).

The AS authenticates the End User, evaluates applicable Resource Owner (RO)
policies (injecting mandatory `return_to_user_actions` or tightening ceiling
limits where policy dictates), presents the clear-language summary and
upper-bound envelope for explicit user consent, and returns the Intent Token
(or issues it via the Token Endpoint using a newly defined response field
`intent_token` alongside or in lieu of an initial access token).

# Consumption Patterns

An Intent Token is consumed by an AS or PDP, never by a Resource Server. This
document defines two composable consumption patterns. Pattern A is the minimal
interoperable path for direct runtime narrowing. Pattern B is used when the
target AS needs to establish or advance a stateful authorization session, for
example in cross-domain or complex multi-party workflows.

## Pattern A: Narrowing via OAuth 2.0 Token Exchange

When the Execution Agent is ready to invoke a specific Resource Server, it
performs an {{RFC8693}} Token Exchange request at the AS or PDP Token
Endpoint:

* `grant_type`: `urn:ietf:params:oauth:grant-type:token-exchange`
* `subject_token`: the serialized Intent Token.
* `subject_token_type`: `urn:ietf:params:oauth:token-type:intent_token`
* `requested_token_type`: `urn:ietf:params:oauth:token-type:access_token`
* `resource`: exact URI of the target Resource Server for the immediate step.
* `authorization_details`: narrowed RAR object describing the exact single
  operation (e.g., `action: "confirm_purchase"`, `amount: "845.00"`,
  `merchant: "airline-x"`).
* `actor_token` and `actor_token_type` (CONDITIONAL):
  * If client-side delegation via ADP ({{app-adp}}) is used, the Execution
    Agent MUST supply the serialized ADP in `actor_token` with
    `actor_token_type` set to `urn:ietf:params:oauth:token-type:adp`, and sign
    the request's PoP proof using the Execution Agent's key bound in the ADP's
    `cnf`.
  * Otherwise, in server-orchestrated multi-agent exchanges without an ADP,
    `actor_token` MAY carry a standard sub-agent authentication credential, or
    be omitted when the Agent Proxy executes the exchange directly using the
    Intent Token's `cnf` key.

~~~http
POST /token HTTP/1.1
Host: pdp.travel-enterprise.example
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7...
Content-Type: application/x-www-form-urlencoded

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Atoken-exchange
&subject_token=eyJhbGciOiJFUzI1NiIsInR5cCI6ImludGVudCtqd3QifQ...
&subject_token_type=urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aintent_token
&actor_token=eyJhbGciOiJFUzI1NiIsInR5cCI6ImFkcCtqd3QifQ...
&actor_token_type=urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aadp
&requested_token_type=urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aaccess_token
&resource=https%3A%2F%2Fapi.airlines.example.com
&authorization_details=%5B%7B%22type%22%3A%22https%3A%2F%2Fschema.example.org%...
~~~
{: #fig-tx-req title="Token Exchange Request with Intent Token and ADP"}

The AS or PDP validates the request according to {{validation-rules}} and, on
success, returns a Downstream Access Token as specified in
{{dat-requirements}}.

## Pattern B: Input to Stateful PAR / Mission Workflows

In cross-domain or complex multi-party workflows, the target AS may need to
establish a stateful authorization context before issuing any Downstream
Access Token. In this pattern, the client submits the Intent Token to the
target AS via a Pushed Authorization Request {{RFC9126}}.

The client includes the serialized Intent Token in the `intent_token`
parameter of the PAR request, together with standard PAR parameters and,
where applicable, its Proof-of-Possession key material. The target AS:

1. validates the Intent Token according to {{validation-rules}}, Steps 1–5,
   including signature, `aud`, revocation status, `approval_context`, and
   provenance;
2. uses the `intent` and `authorization_details` claims to initialize a
   stateful authorization context, such as an OAuth Mission;
3. determines, based on local policy and the `approval_context` value, whether
   interactive user consent or step-up authentication is required before the
   session can proceed; and
4. governs subsequent Token Exchange requests within that stateful context,
   applying the cumulative ledger and return-to-user checks in
   {{validation-rules}}, Steps 6–7.

Pattern B does not replace Pattern A. A deployment MAY use Pattern B to
establish the authorization session and then use Pattern A for each individual
downstream step within that session. When both patterns are used, the
`intent_id` MUST remain invariant across the PAR request and all subsequent
Token Exchange requests for the same task, so that the AS/PDP can enforce
cumulative state consistently.

An AS that receives an Intent Token via PAR but does not support stateful
authorization sessions MUST reject the request with an appropriate OAuth
error rather than silently treating it as a direct Token Exchange request.

# AS/PDP Validation Rules {#validation-rules}

Upon receiving an Intent Token (and optional ADP), the Authorization Server or
Policy Decision Point MUST perform all of the following validations before
issuing any Downstream Access Token:

1. **Cryptographic and Header Verification:** Verify `typ` is `"intent+jwt"`,
   validate the JWS signature against the trusted Intent Issuer's keys
   obtained via {{RFC8414}} metadata discovery, and verify `exp`, `iat`, and
   that the AS/PDP is listed in `aud`.

2. **Revocation, Status List, and Entitlement Check:** Verify that the
   Intent Token (`jti`) and mandate (`intent_id`) have not been revoked. If
   the PDP is separate from the Intent Issuer AS and the `status` claim
   {{I-D.ietf-oauth-status-list}} is present, the PDP MUST retrieve and
   validate the referenced Status List Token to ensure the Intent Token's
   status bit is active prior to granting access. If the Status List Token
   cannot be retrieved or validated, the AS/PDP MUST refuse to issue a
   Downstream Access Token, with a failure reason distinct from revocation,
   so that audit records reflect an incomplete status check rather than a
   revoked token.

   Separately, the AS/PDP MUST verify that the End User's entitlement to the
   resources and actions in the requested envelope still holds at the time
   of use. Revocation status is not a substitute for this entitlement check:
   an entitlement may lapse without any revocation event. If the AS/PDP has
   no local entitlement record for the End User, see {{app-cross-domain}}.

3. **Proof-of-Possession and Optional ADP Chain Verification:**
   * **Without ADP:** Verify that the caller presents valid cryptographic
     Proof-of-Possession (e.g., valid {{RFC9449}} DPoP proof or {{RFC8705}}
     mTLS certificate) matching the `cnf` claim of the Intent Token.
   * **With ADP (`actor_token_type` = `...:adp`):** Apply the ADP validation
     rules in {{app-adp}}, including verification that the ADP `typ` is
     `"adp+jwt"`, `parent_jti` equals the Intent Token's `jti`, the ADP
     signature verifies under the Agent Proxy key bound in the Intent Token's
     `cnf`, and the caller proves possession of the Execution Agent key bound
     in the ADP's `cnf`.

4. **Approval Context Enforcement:** Inspect `intent.approval_context`. If the
   AS/PDP does not support the value, it MUST reject the Intent Token. If the
   value is `"attested_instruction"` and the requested operation requires
   resource owner consent under AS/RO policy, the AS/PDP MUST NOT silently
   issue an access token; it MUST either reject the exchange or trigger
   step-up user confirmation as specified in {{app-step-up}}.

5. **Deterministic Hierarchical Subsumption Check:** Verify that the requested
   `resource`, `scope`, and `authorization_details` are a strict subset of the
   Intent Token's `authorization_details` upper-bound envelope — and, when an
   ADP is present, satisfy the three-tier attenuation invariant:
   `Requested RAR <= ADP RAR <= IntentT RAR`. Any request exceeding target
   `locations`, `actions`, or parameter constraints at any tier MUST be
   rejected with `invalid_target` or `insufficient_scope`.

6. **Stateful Cumulative Ledger Check:** For quantitative constraints (e.g.,
   `cumulative_max_amount`, maximum API call counts), the AS/PDP MUST maintain
   atomic state indexed by `intent.intent_id`. The ledger MUST record each
   entry as `reserved`, `settled`, `indeterminate`, or `released`, and the
   cumulative check MUST be performed over
   `reserved + settled + indeterminate`. A reservation for which no
   Downstream Access Token was issued, and that is not settled within a
   deployment-defined TTL, MUST transition to `released`; otherwise repeated
   reservations become a quota-griefing vector. A reservation for which a
   Downstream Access Token was issued MUST NOT be released on TTL expiry
   alone, since the downstream operation may already have taken place. If
   the TTL expires, or the outcome is otherwise ambiguous (for example a
   timeout, a lost response, or a crash between reservation and
   settlement), the reservation MUST transition to `indeterminate`. An
   `indeterminate` entry MUST move to `settled` only on confirmed settlement,
   and to `released` only on an authoritative report that the downstream
   operation did not take place. The AS/PDP MUST verify that the sum of
   `reserved + settled + indeterminate` amounts under `intent_id` plus the
   current request does not exceed the upper-bound limit (nor the ADP's
   delegated cap, if applicable).

   When multiple sibling ADPs exist under the same `intent_id`, their
   reserved, settled, and indeterminate amounts MUST be aggregated against
   the intent-level `cumulative_max_amount`; checking each ADP only against
   its own delegated cap is insufficient.

   `cumulative_max_amount` is accounted on a per-currency basis. Requests
   denominated in a currency different from the one in the upper-bound
   envelope MUST either be rejected or accounted in a separate per-currency
   ledger under the same `intent_id`. This document does not define an FX
   conversion rule; deployments that support multi-currency tasks MUST state
   their chosen rule explicitly.

   The AS/PDP MUST atomically reserve the quota before issuing the DAT, and
   MUST transition the reservation to `settled`, `indeterminate`, or
   `released` only as set out above. Stateful cumulative ledger requirements
   and deployment options are specified in {{app-ledger}}.

7. **Return-to-User Step-Up Check:** Evaluate whether any requested action or
   parameter matches `return_to_user_actions` in the Intent Token's
   `authorization_details` or local RO step-up policy. If matched, execute the
   step-up flow in {{app-step-up}} before issuing a DAT.

An AS or PDP MAY additionally employ heuristic or AI-assisted semantic
evaluators to assess whether a concrete API call aligns with
`intent.display_summary`. Such semantic checks are strictly advisory and MUST
NOT override or relax the deterministic checks in Steps 5 and 6.

# Downstream Access Token Requirements {#dat-requirements}

Downstream Access Tokens minted from an Intent Token:

* MUST have a short lifetime (typically seconds to a few minutes) sufficient
  only for the immediate API call;
* MUST be audience-restricted (`aud`) to the single target Resource Server
  indicated in `resource`;
* SHOULD be sender-constrained (e.g., via DPoP {{RFC9449}}) to the Execution
  Agent's key;
* SHOULD include provenance claims (such as `intent_id` or `act` claim chains
  per {{RFC8693}}) for end-to-end audit correlation at the Resource Server,
  without requiring the Resource Server to parse or validate the Intent Token
  itself;
* MAY include a `task_basis` claim as defined in
  {{I-D.cadena-oauth-task-basis}}. If present, `task_basis` MUST be derived by
  the AS/PDP from `intent.approval_context` as specified in
  {{app-task-basis}}. A Resource Server MUST NOT treat an absent `task_basis`
  as `"human"`, and MUST use a present `task_basis` only to tighten, not
  relax, its authorization checks. `task_basis` is not a substitute for AS/PDP
  authorization checks and MUST NOT be used by a Resource Server to re-perform
  authorization decisions.

# Security Considerations

## Prompt Injection and Confused Deputy Mitigation

If an Execution Agent processes untrusted third-party content containing
indirect prompt injection, the agent's reasoning loop may attempt to
exfiltrate data or invoke unauthorized tools. Because the Execution Agent only
holds an Intent Token (and optionally a further restricted ADP) bounded to the
original task's `authorization_details` ceiling — and cannot mint Downstream
Access Tokens outside that envelope — the AS/PDP deterministically blocks any
out-of-bounds tool call, while `return_to_user_actions` ensures irreversible
actions within bounds still require human confirmation of exact runtime
targets.

## Forged Host Attestation versus Explicit User Consent

A compromised or malicious conversational host might attempt to fabricate an
Intent Token claiming the user asked for a sensitive action. Distinguishing
`"attested_instruction"` from `"explicit_consent_ui"` ensures that downstream
Authorization Servers and PDPs never mistake an upstream host's prompt
attestation for authenticated resource owner consent when high-privilege
resources are requested.

## Revocation and Emergency Kill-Switch

Users and enterprise Resource Owners MUST be able to terminate an autonomous
agent's ongoing task immediately. Authorization Servers SHOULD support
{{RFC7009}} Token Revocation for Intent Tokens and publish revocation state via
OAuth Status Lists {{I-D.ietf-oauth-status-list}} when external PDPs are
deployed. Upon revocation of an Intent Token or `intent_id`:

1. the AS MUST immediately mark the Intent Token's index as revoked in its
   local ledger and published Status List;
2. PDPs MUST set short caching TTLs on Status List Tokens proportionate to the
   risk profile of downstream actions so that subsequent Token Exchange
   requests and any derived ADPs referencing `parent_jti` are promptly
   rejected; and
3. short lifetimes on already-issued Downstream Access Tokens bound the
   residual exposure window.

Additional security considerations for sub-agent key compromise,
quantitative exhaustion, and stateful cumulative ledger requirements
are discussed in {{app-ledger}} and {{app-adp}}.

# Privacy Considerations

User prompts frequently contain sensitive personal data or confidential
business context.

* **Data Minimization:** Raw natural-language prompts SHOULD NOT be embedded
  verbatim inside Intent Tokens if a structured `authorization_details` object
  and `prompt_hash` suffice.
* **Opacity to Resource Servers:** Because Intent Tokens and ADPs are
  terminated at the AS/PDP and never transmitted to Resource Servers, a hotel
  API never learns that the user is also booking flights, medical appointments,
  or financial transfers as part of the broader task.

Privacy considerations specific to `device_attested_instruction`, including
cross-domain correlation prevention, are specified in {{app-device}}. Privacy
considerations for `task_basis` exposure are specified in {{app-task-basis}}.

# IANA Considerations

## OAuth URI Registrations

This document requests registration of the following URNs in the "OAuth URI"
registry under `urn:ietf:params:oauth:token-type:`:

* `urn:ietf:params:oauth:token-type:intent_token` — Indicates an Intent Token
  as defined in this document.
* `urn:ietf:params:oauth:token-type:adp` — Indicates an Agent Delegation Proof
  (ADP) as defined in {{app-adp}} of this draft.

## Media Type Registration

This document requests registration of the `application/intent+jwt` and
`application/adp+jwt` media types in the "Media Types" registry, along with
corresponding JSON Web Token Claims (`intent`, `parent_jti`) in the "JSON Web
Token Claims" registry (to be completed in a future revision).

--- back

# Gap Analysis (Informative) {#app-gap}

Applying standard OAuth 2.0 {{RFC6749}} flows directly to autonomous agents
introduces three recurring problems.

1. **Over-privileged Long-Lived Tokens:** Granting an agent broad, static
   scopes upfront (e.g., `travel:write`, `payment:execute`) violates the
   principle of least privilege. If the agent suffers from prompt injection or
   goal drift, nothing prevents it from executing unauthorized transactions
   within those broad scopes.

2. **Consent Fatigue versus Deferred Specificity:** Asking the user for
   interactive OAuth consent before every individual tool call breaks
   autonomous execution, while at initial task creation the exact downstream
   endpoint, merchant identifier, or exact transaction amount is not yet known
   — though high-risk action categories requiring explicit human-in-the-loop
   confirmation may already be governed by policy.

3. **Loss of Provenance Across Sub-Agents:** In multi-agent topologies where a
   client-side proxy or orchestrator delegates sub-tasks to execution agents,
   downstream Policy Decision Points and Authorization Servers lack
   cryptographic evidence linking a specific sub-agent API request back to the
   originating user mandate and attenuated delegation chain.

The Intent Token decouples Intent Capture from Runtime Execution Authorization
to address these gaps. A fuller use-case analysis is provided in
{{draft-chen-oauth-agent-authz-use-cases-05}}.

# Complete Architectural Overview (Informative) {#app-arch}

The Intent Token architecture separates the lifecycle of an agentic task into
two distinct layers: the **Intent Capture Layer** and the **Execution Layer**,
while supporting enterprise Resource Owner policy governance and dynamic
return-to-user step-up confirmation.

~~~
+-------------------------------------------------------------------------+
|                          INTENT CAPTURE LAYER                           |
|                                                                         |
|  +----------+  (A) Prompt   +---------------+  (B) Authz/PAR + PubKey   |
|  | End User | ------------> |  Agent Proxy  | -----------------------+  |
|  +----------+               | (Holds Key 1) |                        |  |
|    ^      ^                 +---------------+                        v  |
|    |      |                   |           ^               +-----------+ |
|    |      | (C) Consent UI    | (E) Opt.  | (D) IntentT   |    AS     | |
|    |      +-------------------+   Mint    +-------------- | (Intent   | |
|    |                              IntentT + ADP           |  Issuer)  | |
|    | (M) Step-up Action           to Exec Agent           +-----------+ |
|    |     Confirmation               |                       ^   |   ^   |
+----|--------------------------------|-----------------------|---|---|---+
     |                                |        (F) Metadata,  |   |   |
     |      +-------------------------+        JWKS & Status  |   |   | RO
     |      |                                  List Sync      |   |   | Policy
+----|------|-------------------------------------------------|---|---|---+
|    |      v                 EXECUTION LAYER                 |   v   |   |
|    |  +-----------------+                                   | +-------+ |
|    |  | Execution Agent | --(G) Token Exch (IntentT         | |  RO   | |
|    |  | (Holds Key 2 /  |       [+ ADP] + Narrow RAR + PoP)-|-|Admin  | |
|    |  |  or Key 1)      | <=================================+ +-------+ |
|    |  +-----------------+            |                            |     |
|    |    |           ^                v                            |     |
|    |    |           |     +------------------------------------+  |     |
|    |    | (I) Issue |     |         PDP / Token Service        |<-+     |
|    |    |     DAT   |     |   (Co-located in AS or Separate)   |        |
|    |    |           +---- |                                    |        |
|    |    v                 | (H) Verify PoP, Status List,       |        |
|    |  +-----------------+ |     Req <= ADP <= IntentT & Ledger |        |
|    |  | Resource Server | | (K) Check Return-to-User Actions   |        |
|    |  | (Standard OAuth)| +------------------------------------+        |
|    |  +-----------------+                     |                         |
|    |    ^                                     | (L) Step-up Trigger     |
|    |    | (J) API Call + DAT                  v     (e.g., CIBA)        |
|    +----+------------------------------- [ To AS (Step M) ] <-----------+
+-------------------------------------------------------------------------+
~~~
{: #fig-arch title="Two-Layer Intent Token and Execution Architecture"}

The end-to-end flow proceeds as follows:

* **(A) User Instruction:** The End User provides a natural-language task to
  the Agent Proxy. Resource Owners or enterprise administrators MAY
  pre-configure overarching authorization and step-up policies at both the AS
  and the PDP.
* **(B) Intent Request:** The Agent Proxy parses the task into proposed
  upper-bound constraints and initiates an authorization request (preferably
  via PAR {{RFC9126}}) to the AS, supplying its Proof-of-Possession public key
  (`Key 1`).
* **(C) User Authentication and Consent (Conditional):** When the AS acts as
  the Intent Issuer, it authenticates the End User, evaluates RO policies, and
  renders the upper-bound constraints for explicit user approval.
* **(D) Intent Token Issuance:** The Intent Issuer mints a sender-constrained
  Intent Token bound to `Key 1` via `cnf`.
* **(E) Optional Client-Side Sub-Agent Delegation (ADP):** In multi-agent
  deployments, the Agent Proxy MAY locally mint and sign an ADP using `Key 1`,
  narrowing the scope/RAR bounds for a specific sub-task and binding the ADP
  to the Execution Agent's key (`Key 2`), passing `IntentT` + `ADP` to the
  Execution Agent. See {{app-adp}}.
* **(F) Trust and Revocation Metadata Synchronization:** When the PDP is
  deployed separately from the upstream AS, the PDP obtains the AS's signing
  keys via Metadata Discovery {{RFC8414}} and accesses the AS's OAuth Status
  List {{I-D.ietf-oauth-status-list}}.
* **(G) Runtime Narrowing Request:** The Execution Agent submits the Intent
  Token (and ADP, if delegated) to the PDP/AS via {{RFC8693}} Token Exchange.
* **(H) Deterministic Policy, Chain and State Evaluation:** The PDP/AS verifies
  signatures, revocation status, the optional ADP attenuation chain, and
  updates cumulative consumption state indexed by `intent_id`.
* **(K, L, M) Conditional Return-to-User Step-Up:** If the requested action
  matches `return_to_user_actions`, the PDP suspends DAT issuance and
  initiates step-up confirmation as specified in {{app-step-up}}.
* **(I) Downstream Access Token Issuance:** Upon successful evaluation, the
  PDP/AS issues a short-lived, audience-restricted DAT.
* **(J) Resource Invocation:** The Execution Agent invokes the Resource Server
  using the DAT. The Resource Server performs standard OAuth 2.0 token
  validation with zero awareness of the Intent Token or ADP.

# Return-to-User Step-Up Flow {#app-step-up}

Even when an End User has approved a broad task envelope upfront, enterprise
RO policy or user preference often requires human-in-the-loop confirmation
right before irreversible or high-impact actions are executed with concrete
runtime parameters.

When Step 7 of {{validation-rules}} triggers a return-to-user requirement:

1. **Suspend Silent Issuance:** The PDP/AS MUST NOT immediately issue the
   Downstream Access Token.

2. **Select the Confirmation Channel by `approval_context`:**
   * **`explicit_consent_ui`:** The End User authenticated at the AS when the
     Intent Token was issued. The AS MAY use either mode below.
     * **Backchannel Mode (RECOMMENDED for Autonomous Agents):** If the PDP/AS
       supports asynchronous user confirmation (such as OpenID Connect CIBA
       {{OpenID.CIBA}} or an internal PDP-to-AS backchannel notification API),
       the PDP initiates a step-up confirmation request to the AS referencing
       `intent_id` and the exact narrowed `authorization_details`. Once the End
       User approves on their authentication device, the PDP completes the
       token exchange and issues a single-use or ultra-short-lived DAT bound
       exclusively to those confirmed parameters.
     * **Interactive Redirect / Error Signaling Mode:** The PDP/AS returns an
       OAuth error response (such as `interaction_required` alongside an
       `authorization_uri` or ticket) instructing the Agent Proxy to direct
       the End User back to the AS confirmation UI before retrying the Token
       Exchange.
   * **`attested_instruction`:** The AS has not authenticated the End User for
     this intent and has no account to address a backchannel request to.
     * The AS MUST NOT relay the confirmation through the Agent Proxy or the
       Host. A confirmation returned by the Host carries no more assurance than
       the original attestation.
     * The AS MUST use Interactive Redirect / Error Signaling Mode. The End
       User authenticates at the AS and confirms the narrowed
       `authorization_details` in the AS confirmation UI.
     * After the End User has authenticated, the AS MAY use Backchannel Mode
       for later step-ups under the same `intent_id`.
     * A `login_hint` or `binding_message` supplied by the Agent Proxy MAY help
       the AS locate the End User's account. The AS MUST NOT treat either as
       authentication of the End User.

3. **Asynchronous Tasks:** If an Intent Token carries
   `approval_context: "attested_instruction"`, a non-empty
   `return_to_user_actions`, and `interaction_mode: "asynchronous"`, and the AS
   has no backchannel to the End User, the AS MUST reject the Intent Token
   with `interaction_required` when it is first presented (in the PAR of
   section 5.2 or the first Token Exchange). The AS MUST NOT accept the token
   and fail later at Step 1.

   This rule does not cover `approval_context: "device_attested_instruction"`.
   How an AS confirms an asynchronous task in that mode is left to the
   extension profile that defines it; see {{app-device}}.

# Stateful Cumulative Ledger Requirements and Deployment Options {#app-ledger}

The ledger states, sibling-ADP aggregation, and per-currency accounting rules
in Step 6 apply regardless of which deployment option below is chosen. Without
stateful tracking at the AS/PDP, an agent holding an Intent Token with
a ceiling of $2,000 could perform five separate Token Exchanges for $500 each,
exceeding the user's mandate. The normative stateful ledger check is defined
in Step 6 of {{validation-rules}}.

This document does not mandate a particular storage or coordination
technology. Deployments MAY satisfy the atomicity and aggregation requirements
in Step 6 using any mechanism that provides equivalent guarantees, including:

1. **Single authoritative PDP with serialized check-then-act:** A single
   execution surface that serializes check-then-act operations for a given
   `intent_id` satisfies the atomicity requirement; a shared atomic store is
   not required in this branch. This is the simplest option for small
   deployments.
2. **Shared atomic state store:** Multiple PDPs coordinate quota consumption
   against a shared atomic state store.
3. **Other equivalent mechanisms:** Any other mechanism that provides
   equivalent atomic reservation, settlement, release, and sibling-ADP
   aggregation guarantees for a given `intent_id`. A distributed ledger or
   consensus-based store is one possible example, but it is not required and
   is not the default.

The choice among these options is a deployment decision, but it MUST be made
explicitly and consistently for each `intent_id`.

# Optional Agent Delegation Proof (ADP) {#app-adp}

In multi-agent architectures where an Agent Proxy delegates a concrete
sub-task to a specialized Execution Agent without making an intermediate round
trip to the AS, the Agent Proxy MAY mint an **Agent Delegation Proof (ADP)**.
An ADP cryptographically attenuates the Intent Token's upper-bound envelope
and binds the delegated sub-task to the Execution Agent's Proof-of-Possession
key.

An ADP MUST be a signed JWT {{RFC7519}} conforming to the following rules:

* **JOSE Header:**
  * `typ`: MUST be `"adp+jwt"`.
  * `alg`: asymmetric digital signature algorithm matching the key bound in
    the parent Intent Token's `cnf` claim.
  * `jwk` or `kid`: public key identifier corresponding to the Agent Proxy's
    `cnf` key in the parent Intent Token.
* **JWT Payload Claims:**
  * `iss` (REQUIRED): the `client_id` of the Agent Proxy.
  * `sub` (REQUIRED): identifier of the delegated Execution Agent.
  * `aud` (REQUIRED): identifier of the target PDP or AS Token Endpoint.
  * `iat` and `exp` (REQUIRED): issuance and expiration timestamps. `exp`
    MUST NOT exceed the parent Intent Token's `exp`.
  * `jti` (REQUIRED): unique identifier for replay detection.
  * `parent_jti` (REQUIRED): MUST equal the `jti` of the accompanying Intent
    Token.
  * `cnf` (REQUIRED): confirmation claim {{RFC7800}} containing the Execution
    Agent's public key thumbprint (e.g., `jkt`), which the Execution Agent
    will use to prove possession at the PDP/AS.
  * `authorization_details` (REQUIRED): a narrowed {{RFC9396}} array that MUST
    be a strict subset of the parent Intent Token's `authorization_details`.
    An ADP MUST NOT remove or weaken any `return_to_user_actions` constraints
    inherited from the parent Intent Token.

### Non-Normative ADP Example

~~~json
{
  "iss": "agent-proxy-v2",
  "sub": "flight-exec-agent-07",
  "aud": "https://pdp.travel-enterprise.example/token",
  "iat": 1774396850,
  "exp": 1774397450,
  "jti": "adp-99201b",
  "parent_jti": "it-8f92a1c4-001",
  "cnf": {
    "jkt": "fUHyO2r2Z3_5Lp8xK1vN9mQ7wR4tY6uI8oP0aS2dF4g"
  },
  "authorization_details": [
    {
      "type": "https://schema.example.org/agent/travel_booking",
      "locations": ["https://api.airlines.example.com"],
      "actions": ["search", "confirm_purchase"],
      "destination": "TYO",
      "cumulative_max_amount": {
        "currency": "USD",
        "amount": "1100.00"
      }
    }
  ]
}
~~~
{: #fig-adp-example title="Example Decoded Agent Delegation Proof (ADP)"}

## ADP Validation Rules

When an ADP is present (`actor_token_type` = `...:adp`), the AS/PDP MUST:

a. verify the ADP's `typ` is `"adp+jwt"`, `exp` is valid and does not exceed
   the Intent Token's `exp`, and `parent_jti` equals the Intent Token's `jti`;
b. verify the ADP's JWS signature using the Agent Proxy public key bound in
   the parent Intent Token's `cnf` claim; and
c. verify that the caller presents valid cryptographic Proof-of-Possession
   matching the Execution Agent key bound in the ADP's `cnf` claim.

## Security Consideration: Sub-Agent Key Compromise

Splitting the client architecture into an Agent Proxy (`Key 1`) and transient
Execution Agents (`Key 2`) limits blast radius. Because an Execution Agent
never possesses `Key 1`, it cannot use the raw Intent Token directly nor mint
new ADPs for lateral movement; compromise of `Key 2` exposes at most the
narrowly attenuated subset and short expiration window granted in that single
ADP.

# `task_basis` Derivation and Exposure {#app-task-basis}

If a DAT carries `task_basis` as defined in
{{I-D.cadena-oauth-task-basis}}, the AS/PDP MUST derive it from
`intent.approval_context` as follows:

* `explicit_consent_ui` maps to `"human"`;
* `attested_instruction` maps to `"agent"`.

This version does not define a mapping for `device_attested_instruction`; that
mapping is left to the extension profile defining that approval mode.

The authorization-level distinction remains at the AS/PDP (see
{{validation-rules}}, Step 4 and Step 7). `task_basis` on a DAT is not a
substitute for those checks and MUST NOT be used by a Resource Server to
re-perform authorization decisions. Its purpose is limited to Resource
Server-local audit tiering and risk policy on an already-authorized request.

Carrying `task_basis` in a DAT reveals to the Resource Server whether the End
User was directly involved in initiating the task. Deployments should carry it
only where that distinction is needed for Resource Server policy, and should
assess whether the distinction between `explicit_consent_ui` and
`attested_instruction` creates an unacceptable side channel across Resource
Servers.

# Cross-Domain Subject Mapping {#app-cross-domain}

When an AS or PDP accepts an Intent Token issued by a distinct upstream Intent
Issuer (`iss` != local AS URI), the AS/PDP MUST NOT blindly treat `sub` as a
local user identifier. It MUST authenticate the trust relationship with `iss`
and map the `(iss, sub)` pair to a local resource owner account according to
explicit federation policy.

An AS or PDP that has no local account for the End User, and whose policy
requires only that an End User authenticated by the Intent Issuer stands
behind the mandate, MAY accept the Intent Token without mapping the `(iss,
sub)` pair, after authenticating its trust relationship with `iss`. The Intent
Issuer SHOULD then issue each such AS or PDP its own Intent Token carrying a
pairwise `sub`, as in Section 8 of {{OpenID.Core}}, so that the `sub` alone
does not let them correlate the End User and only the Intent Issuer can relate
the `sub` to the End User. A single Intent Token listing several ASs or PDPs
in `aud` carries one `sub` and cannot be pairwise. The `intent_id` and `cnf`
values stay the same across the Intent Tokens for one task, which lets ASs or
PDPs that compare them link those requests to one End User.

The absence of a local account does not relieve the AS/PDP of the
entitlement check in Step 2 of {{validation-rules}}. Such a PDP MUST either
obtain entitlement status from the Intent Issuer or another trusted source,
or refuse the request; it MUST NOT treat the absence of a local entitlement
record as a pass.

# `device_attested_instruction` Extension {#app-device}

The `"device_attested_instruction"` approval context addresses scenarios where
the AS is unavailable or the Host is untrusted, providing a cryptographic
proof of user mandate from a device-held trust root. The detailed data
structures, cryptographic mechanics, and binding to delegation identifiers
(e.g., `dlg_id`) for this mode are deferred to a separate dedicated extension
profile.

The device key MUST be enrolled with the AS, or with a party the AS trusts,
before the Intent Token is issued, because a signature from a key the AS has
not seen before shows only that some device signed.

To prevent cross-domain tracking, the cryptographic keys and attestations used
for this mode MUST be scoped to the specific Authorization Server's trust
domain. The approval artifact and whatever key or attestation verifies it MUST
NOT carry any value common to two approvals from the same device that reach
ASs or PDPs in different trust domains. A single global device key or an
attestation certificate unique to the device would allow ASs to correlate the
End User, undermining the privacy protections of the pairwise `sub`.
Implementations MUST use a unique key or key pair and domain-scoped
attestation per AS or PDP trust domain. This aligns with the privacy model of
WebAuthn {{WebAuthn}}, which scopes each credential strictly to one Relying
Party.

# Acknowledgements

The inspiration for the "Intent Token" came from addressing gap 3.1
"authorization context gap" in the Use case and gap analysis.

The authors would like to thank Steve Tout, Karl McGuinness, M.Thumilan,
Yaron Sheffer, KARTHIK RAMPALLI, Yawei Su, Marc Miro i Rierola, Cliff
Singletary, and Jiahui Miao for commenting, contributing and providing
feedback on this draft.
