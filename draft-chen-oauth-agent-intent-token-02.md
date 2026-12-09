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
  RFC9436:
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


--- abstract

Autonomous Artificial Intelligence (AI) agents translate high-level, often
ambiguous natural-language instructions from end users into multi-step chains
of downstream API invocations. Traditional OAuth 2.0 authorization mechanisms
bind access tokens to static, pre-configured scopes or fine-grained resource
parameters known at the time of user consent, leaving a semantic gap when an
agent dynamically determines exact execution parameters at runtime.

This document specifies the Intent Token, a cryptographically signed,
sender-constrained JSON Web Token (JWT) profile that captures
user-approved authorization bounds, host-attested user instructions or
device-attested user instructions,
together with an upper-bound authorization envelope and optional step-up
action triggers. Rather than being presented directly to Resource Servers, an
Intent Token serves as a verifiable input artifact at the Authorization
Server or a dedicated Policy Decision Point (PDP) — either exchanged via
OAuth 2.0 Token Exchange (RFC 8693) — optionally accompanied by a client-side
Agent Delegation Proof (ADP) — for short-lived, narrowly scoped downstream
access tokens, or submitted via Pushed Authorization Requests (RFC 9126) to
establish or advance a stateful authorization workflow.

--- middle

# Introduction

In agentic computing environments, an end user typically delegates a
goal-oriented task to an AI agent using natural language (e.g., "Book me a
flight to Tokyo next Tuesday under $1,200 and reserve a hotel near the
venue"). Unlike traditional web or mobile applications whose API calls are
deterministic at the moment of user interaction, an AI agent plans dynamically,
discovers tools at runtime, delegates sub-tasks to specialized execution
agents, and executes multiple API calls across potentially distinct Resource
Servers (RSs).

As analyzed in {{draft-chen-oauth-agent-authz-use-cases-05}}, applying standard
{{RFC6749}} flows directly to autonomous agents introduces several security
and operational challenges:

1. **Over-privileged Long-Lived Tokens:** Granting an agent broad, static
   scopes upfront (e.g., `travel:write`, `payment:execute`) violates the
   principle of least privilege. If the agent suffers from prompt injection or
   goal drift, nothing prevents it from executing unauthorized transactions
   within those broad scopes.
2. **Consent Fatigue vs. Deferred Specificity:** Asking the user for
   interactive OAuth consent before every individual tool call breaks
   autonomous execution, while at initial task creation the exact downstream
   endpoint, merchant identifier, or exact transaction amount is not yet known
   — though high-risk action categories requiring explicit human-in-the-loop
   confirmation may already be governed by policy.
3. **Loss of Provenance Across Sub-Agents:** In multi-agent topologies where a
   client-side proxy or orchestrator delegates sub-tasks to execution agents,
   downstream Policy Decision Points (PDPs) and Authorization Servers (ASs)
   lack cryptographic evidence linking a specific sub-agent API request back
   to the originating user mandate and attenuated delegation chain.

This document addresses these gaps by decoupling **Intent Capture** from
**Runtime Execution Authorization**. It defines the **Intent Token**
(`intent+jwt`), a structured, sender-constrained JWT {{RFC7519}} that binds:

* The originating user identity and enterprise policy context;
* A structured representation of the user's intent and its provenance level
  (distinguishing explicit user consent at an AS from an attested user
  instruction captured by a conversational host);
* A deterministic upper-bound authorization envelope expressed using Rich
  Authorization Requests (RAR) {{RFC9396}}, including optional declarations of
  sensitive actions requiring dynamic return-to-user confirmation; and
* Proof-of-Possession (PoP) key material {{RFC7800}} binding the token to the
  authorized OAuth client or Agent Proxy.

Crucially, an Intent Token is **never** presented directly to a Resource
Server as a bearer credential. Resource Servers remain completely agnostic to
Intent Tokens and continue to validate standard OAuth 2.0 access tokens (e.g.,
{{RFC9068}}). Instead, the Intent Token is consumed by an Authorization Server
or a trusted execution-layer Policy Decision Point (PDP) either to mint
narrow, short-lived Downstream Access Tokens (DATs) via {{RFC8693}} —
optionally narrowed further by a client-signed Agent Delegation Proof (ADP) —
or as cryptographic input to a stateful authorization session initiated via
{{RFC9126}}.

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
: The party that mints and signs an Intent Token. Depending on the deployment
  topology, this is either an Authorization Server (after authenticating the
  user and obtaining consent) or a trusted Conversational Host / Orchestrator
  attesting to the user's raw instruction.

Agent Proxy (Client):
: An OAuth 2.0 client component that holds the primary Proof-of-Possession
  private key bound to the Intent Token, manages user/AS interaction in the
  Intent Layer, and optionally delegates attenuated permissions to specialized
  Execution Agents. In single-agent deployments, the Agent Proxy and Execution
  Agent are co-located as a single logical OAuth client.

Execution Agent:
: The runtime autonomous software entity that plans tool invocations, requests
  Downstream Access Tokens from a PDP/AS, and invokes Resource Servers.

Agent Delegation Proof (ADP):
: An OPTIONAL, client-signed, sender-constrained JWT (`typ: "adp+jwt"`) minted
  locally by an Agent Proxy to delegate a strictly narrowed subset of the
  Intent Token's authorization envelope to a specific Execution Agent's key.

Policy Decision Point (PDP):
: The logical or standalone authorization component in the Execution Layer
  that validates Intent Tokens (and optional ADPs), checks token revocation
  status (e.g., via {{I-D.ietf-oauth-status-list}}), enforces policy and
  cumulative state bounds, coordinates dynamic step-up user confirmation when
  required, and issues Downstream Access Tokens (DATs). The PDP MAY be
  co-located within the Authorization Server or deployed as a dedicated
  token-issuing enforcement component trusted by the Resource Server.

Downstream Access Token (DAT):
: A short-lived, narrowly scoped OAuth 2.0 access token issued by an AS or PDP
  for a specific Resource Server invocation after validating an Intent Token.

Approval Context:
: Metadata within an Intent Token indicating whether the user explicitly
  approved the bounded authorization envelope at a trusted Authorization
  Server UI (`explicit_consent_ui`), or merely submitted a natural-language
  prompt captured by an upstream host (`attested_instruction`).

Task Basis (`task_basis`):
: An OPTIONAL claim in a Downstream Access Token, as defined in
  {{I-D.cadena-oauth-task-basis}}, derived by the AS/PDP from
  `approval_context` to indicate how the task was initiated. A Resource
  Server uses it only for local audit and risk policy.

Upper-Bound Envelope:
: The maximum permissible set of resources, actions, quantitative limits, and
  temporal constraints defined in the Intent Token's `authorization_details`
  claim, from which all downstream access tokens MUST be strictly derived.

# Architectural Overview

The Intent Token architecture separates the lifecycle of an agentic task into
two distinct layers: the **Intent Capture Layer** and the **Execution Layer**,
while supporting enterprise Resource Owner (RO) policy governance and dynamic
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
  the Agent Proxy (OAuth Client). Resource Owners (RO) or enterprise
  administrators MAY pre-configure overarching authorization and step-up
  policies at both the AS and the PDP.
* **(B) Intent Request:** The Agent Proxy parses the task into proposed
  upper-bound constraints and initiates an authorization request (preferably
  via PAR {{RFC9126}}) to the AS, supplying its Proof-of-Possession public key
  (`Key 1`).
* **(C) User Authentication & Consent (Conditional):** When the AS acts as the
  Intent Issuer for an approved mandate, it authenticates the End User,
  evaluates RO policies (determining whether specific high-risk sub-actions
  require runtime return-to-user confirmation), and renders the upper-bound
  constraints for explicit user approval. (In topologies where a trusted Host
  mints an attested instruction token directly, Step C is deferred to the
  downstream AS/PDP).
* **(D) Intent Token Issuance:** The Intent Issuer mints a sender-constrained
  Intent Token (`IntentT`, bound to `Key 1` via `cnf`) containing the user's
  `intent` object, `approval_context`, and `authorization_details` ceiling
  (including any `return_to_user_actions` rules).
* **(E) Optional Client-Side Sub-Agent Delegation (ADP):** In single-agent
  deployments, the Agent Proxy acts directly as the Execution Agent. In
  multi-agent deployments, the Agent Proxy MAY locally mint and sign an
  **Agent Delegation Proof (ADP)** using `Key 1`, narrowing the scope/RAR
  bounds for a specific sub-task and binding the ADP to the Execution Agent's
  key (`Key 2`), passing `IntentT` + `ADP` to the Execution Agent.
* **(F) Trust & Revocation Metadata Synchronization:** When the PDP is
  deployed separately from the upstream AS, the PDP obtains the AS's signing
  keys via Metadata Discovery {{RFC8414}} (`jwks_uri`) and accesses the AS's
  OAuth Status List {{I-D.ietf-oauth-status-list}} to verify revocation status
  without passing the Intent Token over untrusted channels.
* **(G) Runtime Narrowing Request:** Prior to invoking a specific tool, the
  Execution Agent submits the Intent Token (and `ADP`, if delegated) to the
  PDP/AS (e.g., via {{RFC8693}} Token Exchange), requesting a narrowly scoped
  Downstream Access Token (DAT) matching ONLY the immediate API call,
  accompanied by a cryptographic Proof-of-Possession signature.
* **(H) Deterministic Policy, Chain & State Evaluation:** The PDP/AS verifies
  the Intent Token signature, checks its revocation status (via local ledger
  or Token Status List), validates the optional ADP signature and attenuation
  chain (`Requested RAR <= ADP RAR <= IntentT RAR`), and updates cumulative
  consumption state (e.g., remaining budget) indexed by `intent_id`.
* **(K, L, M) Conditional Return-to-User Step-Up:** In Step (K), the PDP
  checks whether the concrete requested action matches any entry in
  `return_to_user_actions` (or local RO step-up policy). If triggered, the PDP
  suspends DAT issuance and initiates an out-of-band step-up request to the AS
   in Step (L) (e.g., via OAuth CIBA {{RFC9436}}), prompting the End User in
  Step (M) to approve the exact concrete parameters before proceeding.
* **(I) Downstream Access Token Issuance:** Upon successful policy evaluation
  (and step-up confirmation, if applicable), the PDP/AS issues a short-lived,
  audience-restricted Downstream Access Token (`DAT`).
* **(J) Resource Invocation:** The Execution Agent invokes the Resource Server
  using the `DAT`. The Resource Server performs standard OAuth 2.0 token
  validation with zero awareness of the upstream Intent Token or ADP.

## Composable Protocol Patterns

Because agentic ecosystems vary in complexity, this draft supports two
composable consumption patterns for an Intent Token:

1. **Pattern A — Direct Token Exchange (Standalone Enforcement):** The
   Execution Agent presents the Intent Token as the `subject_token` (and an
   optional ADP or sub-agent credential as the `actor_token`) at the PDP/AS
   Token Endpoint using {{RFC8693}} to directly obtain narrow Downstream
   Access Tokens for each downstream step.
2. **Pattern B — Input to Stateful Authorization Sessions (e.g., PAR /
   Mission Flows):** In cross-domain or complex multi-party workflows, a
   client presents an Intent Token (for example, an `attested_instruction`
   token minted by an AI Host) to a target AS via a Pushed Authorization
   Request {{RFC9126}}. The target AS uses the Intent Token as verifiable
   intent context to establish a stateful authorization session ("Mission"),
   trigger interactive user consent or step-up authentication if needed, and
   subsequently govern token issuance under that session.

# Intent Token and ADP Formats

## Intent Token JOSE Header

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

## Intent Token JWT Payload Claims

An Intent Token payload MUST contain the following standard and intent-specific
claims:

* `iss` (REQUIRED): URI identifying the Intent Issuer (Authorization Server or
  trusted Conversational Host).
* `sub` (REQUIRED): Identifier of the End User on whose behalf the agent acts,
  scoped to the `iss` namespace.
* `aud` (REQUIRED): Identifier(s) of the Authorization Server(s) or Policy
  Decision Point(s) authorized to consume this Intent Token. A Resource Server
  URI MUST NOT appear as the sole `aud` of an Intent Token.
* `iat` (REQUIRED): NumericDate of issuance.
* `exp` (REQUIRED): NumericDate of expiration. The lifetime of an Intent Token
  MUST be bounded to the expected duration of the task.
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
    cumulative state (e.g., total budget spent) across token instances.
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
    * `"device_attested_instruction"`: A verifiable user-side approval artifact
      originating from a device-held trust root confirms the user's intent.
      This mode addresses scenarios where the AS is unavailable or the Host is
      untrusted, providing a cryptographic proof of user mandate. The detailed
      data structures, cryptographic mechanics, and binding to delegation
      identifiers (e.g., `dlg_id`) for this mode are deferred to a separate
      dedicated extension profile. The device key MUST be enrolled with the
      AS, or with a party the AS trusts, before the Intent Token is issued,
      because a signature from a key the AS has not seen before shows only
      that some device signed. To prevent cross-domain tracking, the
      cryptographic keys and attestations used for this mode MUST be scoped
      to the specific Authorization Server's trust domain, as detailed in
      Section 6. When a Downstream Access Token carries a `task_basis` claim, its value is
  derived from this claim as described in {{dat-requirements}}.
  * `interaction_mode` (OPTIONAL): String indicating whether the End User is
    expected to be present while the task runs. Defined values are
    `"synchronous"` (the End User is waiting on the task) and `"asynchronous"`
    (the task runs in the background). When absent, the AS MUST treat the task
    as `"asynchronous"`. A false `"synchronous"` value gains the Agent Proxy
    nothing because a redirect nobody answers ends in denial.
  * `display_summary` (RECOMMENDED): Concise, human-readable summary of the
    task presented to or provided by the user.
  * `prompt_hash` (OPTIONAL): Base64url-encoded SHA-256 digest of the canonical
    originating user prompt, used for forensic auditability and tamper
    detection.
* `authorization_details` (REQUIRED): A JSON array conforming to Rich
  Authorization Requests {{RFC9396}} that defines the **Upper-Bound Envelope**
  permitted for this intent. In addition to standard RAR fields (`type`,
  `locations`, `actions`, and domain-specific limits such as `max_amount`), an
  authorization details object MAY contain:
  * `return_to_user_actions` (OPTIONAL): An array of action strings or
    structured condition objects specifying high-sensitivity operations within
    the approved envelope that MUST NOT be granted a Downstream Access Token
    silently, and instead require runtime step-up user confirmation at the
    moment of execution (see {{step-up-flow}}).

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

## Optional Agent Delegation Proof (ADP) Format {#adp-format}

In multi-agent architectures where an Agent Proxy delegates a concrete
sub-task to a specialized Execution Agent without making an intermediate round
trip to the AS, the Agent Proxy MAY mint an **Agent Delegation Proof (ADP)**.
An ADP cryptographically attenuates the Intent Token's upper-bound envelope
and binds the delegated sub-task to the Execution Agent's Proof-of-Possession
key.

An ADP MUST be a signed JWT {{RFC7519}} conforming to the following rules:

* **JOSE Header:**
  * `typ`: MUST be `"adp+jwt"`.
  * `alg`: Asymmetric digital signature algorithm matching the key bound in
    the parent Intent Token's `cnf` claim.
  * `jwk` or `kid`: Public key identifier corresponding to the Agent Proxy's
    `cnf` key in the parent Intent Token.
* **JWT Payload Claims:**
  * `iss` (REQUIRED): The `client_id` of the Agent Proxy.
  * `sub` (REQUIRED): Identifier of the delegated Execution Agent.
  * `aud` (REQUIRED): Identifier of the target PDP or AS Token Endpoint.
  * `iat` and `exp` (REQUIRED): Issuance and expiration timestamps. `exp` MUST
    NOT exceed the parent Intent Token's `exp`.
  * `jti` (REQUIRED): Unique identifier for replay detection.
  * `parent_jti` (REQUIRED): MUST equal the `jti` of the accompanying Intent
    Token, cryptographically linking the ADP to that exact Intent Token.
  * `cnf` (REQUIRED): Confirmation claim {{RFC7800}} containing the Execution
    Agent's public key thumbprint (e.g., `jkt`), which the Execution Agent
    will use to prove possession at the PDP/AS.
  * `authorization_details` (REQUIRED): A narrowed {{RFC9396}} array that MUST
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

# Protocol Flows and Processing Rules

The architecture is divided into three distinct phases to ensure separation of concerns, mitigate prompt injection risks at the Authorization Server (AS), and enforce the principle of least privilege during agent delegation.

## Phase 1: Intent Capture Phase

In this phase, the user's unstructured request is translated into a structured authorization envelope. The AS (acting as the Intent Issuer) evaluates user consent based solely on structured parameters, remaining completely blind to the unstructured prompt.

~~~
+----------+       +-------------+       +-------------------+
| End User |       | Agent Proxy |       | AS (Intent Issuer)|
+----------+       +-------------+       +-------------------+
     |                    |                        |
     | 1. Unstructured    |                        |
     |    Prompt          |                        |
     |------------------->|                        |
     |                    | 2. Parse & Structure   |
     |                    |    (Generate RAR)      |
     |                    |                        |
     |                    | 3. Request Intent Token|
     |                    |    (RAR + PoP Key 1)   |
     |                    |----------------------->|
     |                    |                        |
     | 4. Authenticate & Consent (Structured Only) |
     |<------------------------------------------->|
     |                    |                        |
     |                    | 5. Issue Intent Token  |
     |                    |    (Bound to Key 1)    |
     |                    |<-----------------------|
~~~
{: #fig-intent-capture title="Interaction Flow: Intent Capture Phase"}

**Step-by-Step Description:**

1. **User Input:** The End User provides an unstructured, natural language prompt (e.g., "Book a flight to Paris and arrange a hotel") to the Agent Proxy.
2. **Structuring:** The Agent Proxy's reasoning engine parses the prompt and generates a structured Rich Authorization Request (RAR) representing the upper bound of required permissions.
3. **Token Request:** The Agent Proxy requests an Intent Token from the AS, providing the structured RAR and its Proof-of-Possession (PoP) public key (`Key 1`).
4. **Consent:** The AS authenticates the user and presents a consent screen based *strictly* on the structured RAR. The AS does not process the unstructured prompt, structurally mitigating prompt injection risks.
5. **Issuance:** Upon user consent, the AS issues the Intent Token to the Agent Proxy. The token contains the structured authorization bounds and is cryptographically bound to `Key 1`.

## Phase 2: Agent Delegation Phase

When the Agent Proxy orchestrates specialized sub-agents (Execution Agents), it must securely delegate a subset of its authority without leaking the user's original unstructured context.

~~~
+-------------+                               +-----------------+
| Agent Proxy |                               | Execution Agent |
| (Main Agent)|                               | (Sub-Agent)     |
+-------------+                               +-----------------+
       |                                               |
       | 1. Decompose Task & Determine Sub-scope       |
       |                                               |
       | 2. Request Sub-Agent Public Key               |
       |---------------------------------------------->|
       |                                               |
       | 3. Provide PoP Public Key (Key 2)             |
       |<----------------------------------------------|
       |                                               |
       | 4. Generate Agent Delegation Proof (ADP)      |
       |    - Narrowed RAR (Subset of IntentT)         |
       |    - Bound to Key 2                           |
       |    - Signed by Key 1                          |
       |                                               |
       | 5. Provision Intent Token + ADP               |
       |---------------------------------------------->|
~~~
{: #fig-agent-delegation title="Interaction Flow: Agent Delegation Phase"}

**Step-by-Step Description:**

1. **Task Decomposition:** The Agent Proxy breaks down the mission and identifies a specialized Execution Agent for a specific sub-task (e.g., flight booking only).
2. **Key Discovery:** The Agent Proxy requests the cryptographic identity of the Execution Agent.
3. **Key Provisioning:** The Execution Agent provides its PoP public key (`Key 2`).
4. **ADP Generation:** The Agent Proxy generates an Agent Delegation Proof (ADP). This is a signed JWT containing a narrowed RAR (strictly a subset of the Intent Token's scope), bound to `Key 2`, and signed by `Key 1`.
5. **Provisioning:** The Agent Proxy sends the original Intent Token and the ADP to the Execution Agent. The Execution Agent now has cryptographic proof of delegation but remains isolated from unnecessary user context.

## Phase 3: Authorization Execution Phase

In the final phase, the Execution Agent exchanges its delegated proofs for a standard Downstream Access Token (DAT) to invoke the Resource Server (RS). The RS remains unaware of the complex agent orchestration.

~~~
+-----------------+       +-----+       +-------------------+       +----+
| Execution Agent |       | PDP |       | AS (Token Issuer) |       | RS |
+-----------------+       +-----+       +-------------------+       +----+
         |                   |                    |                   |
         | 1. Token Exchange Request              |                   |
         |    (IntentT + ADP + PoP Signature)     |                   |
         |------------------>|                    |                   |
         |                   | 2. Validate Chain  |                   |
         |                   |    & Evaluate      |                   |
         |                   |                    |                   |
         |                   | 3. Request DAT     |                   |
         |                   |------------------->|                   |
         |                   |                    |                   |
         |                   | 4. Issue DAT       |                   |
         |                   |<-------------------|                   |
         |                   |                    |                   |
         | 5. Return DAT     |                    |                   |
         |<------------------|                    |                   |
         |                   |                    |                   |
         | 6. API Request (Bearer/DPoP DAT)       |                   |
         |----------------------------------------------------------->|
         |                   |                    |                   |
         | 7. API Response   |                    |                   |
         |<-----------------------------------------------------------|
~~~
{: #fig-authorization-execution title="Interaction Flow: Authorization Execution Phase"}

**Step-by-Step Description:**

1. **Token Exchange:** The Execution Agent initiates a Token Exchange (RFC 8693) with the Policy Decision Point (PDP), presenting the Intent Token, the ADP, and a signature proving possession of `Key 2`.
2. **Validation:** The PDP validates the cryptographic chain (Intent Token signature, ADP signature by Key 1, Execution Agent signature by Key 2) and ensures the requested operation is within the bounds of the ADP and Intent Token.
3. **DAT Request:** Upon successful evaluation, the PDP requests a Downstream Access Token (DAT) from the AS.
4. **DAT Issuance:** The AS issues a standard OAuth 2.0 Access Token (DAT) scoped specifically for the immediate API call.
5. **DAT Return:** The PDP returns the DAT to the Execution Agent.
6. **Resource Invocation:** The Execution Agent sends the API request to the Resource Server (RS), using the DAT as a standard Bearer or DPoP token.
7. **Execution:** The RS validates the DAT using standard OAuth 2.0 mechanisms (completely unaware of the upstream Intent Token or ADP logic) and serves the request.

## Obtaining an Intent Token

To request an Intent Token, the Agent Proxy SHOULD submit a Pushed
Authorization Request {{RFC9126}} to the AS carrying:

1. `authorization_details`: Proposed upper-bound RAR object(s) derived from
   the user's task;
2. Proof-of-Possession binding (e.g., a DPoP proof header {{RFC9449}}
   establishing the key thumbprint to be placed in `cnf`); and
3. Standard OAuth parameters (`client_id`, `response_type`, etc.).

The AS authenticates the End User, evaluates applicable Resource Owner (RO)
policies (injecting mandatory `return_to_user_actions` or tightening ceiling
limits where policy dictates), presents the clear-language summary and
upper-bound envelope for explicit user consent, and returns the Intent Token
(or issues it via the Token Endpoint using a newly defined response field
`intent_token` alongside or in lieu of an initial access token).

## Pattern A: Narrowing via OAuth 2.0 Token Exchange

When the Execution Agent is ready to invoke a specific Resource Server, it
performs an {{RFC8693}} Token Exchange request at the AS or PDP Token
Endpoint:

* `grant_type`: `urn:ietf:params:oauth:grant-type:token-exchange`
* `subject_token`: The serialized Intent Token.
* `subject_token_type`: `urn:ietf:params:oauth:token-type:intent_token`
* `requested_token_type`: `urn:ietf:params:oauth:token-type:access_token`
* `resource`: Exact URI of the target Resource Server for the immediate step.
* `authorization_details`: Narrowed RAR object describing the exact single
  operation (e.g., `action: "confirm_purchase"`, `amount: "845.00"`,
  `merchant: "airline-x"`).
* `actor_token` & `actor_token_type` (CONDITIONAL):
  * If client-side delegation via ADP ({{adp-format}}) is used, the Execution
    Agent MUST supply the serialized ADP in `actor_token` with
    `actor_token_type` set to `urn:ietf:params:oauth:token-type:adp`, and sign
    the request's PoP proof (e.g., `DPoP` header) using the Execution Agent's
    key bound in the ADP's `cnf`.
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
&authorization_details=%5B%7B%22type%22%3A%22https%3A%2F%2Fschema.example.org%2Fagent%2Ftravel_booking%22%2C%22actions%22%3A%5B%22confirm_purchase%22%5D%2C%22amount%22%3A%7B%22currency%22%3A%22USD%22%2C%22amount%22%3A%22845.00%22%7D%7D%5D
~~~
{: #fig-tx-req title="Token Exchange Request with Intent Token and ADP"}

## Pattern B: Input to Stateful PAR / Mission Workflows

In scenarios where an Intent Token carries `approval_context:
"attested_instruction"` (for example, signed by an enterprise AI Assistant
Host) or targets a separate domain's AS, the client MAY include the
`intent_token` parameter in a Pushed Authorization Request {{RFC9126}} to the
target AS.

The target AS validates the Intent Token's signature and provenance, uses its
`intent` and `authorization_details` claims to initialize a stateful
authorization context (such as an OAuth Mission), determines whether
interactive user consent is required based on local policy, and governs
subsequent token exchanges within that stateful context.

## Normative AS / PDP Validation Rules {#validation-rules}

Upon receiving an Intent Token (and optional ADP), the Authorization Server or
Policy Decision Point MUST perform all of the following validations before
issuing any Downstream Access Token (DAT):

1. **Cryptographic & Header Verification:** Verify `typ` is `"intent+jwt"`,
   validate the JWS signature against the trusted Intent Issuer's keys
   obtained via {{RFC8414}} metadata discovery, and verify `exp`, `iat`, and
   that the AS/PDP is listed in `aud`.
2. **Revocation & Status List Check:** Verify that the Intent Token (`jti`)
   and mandate (`intent_id`) have not been revoked. If the PDP is separate
   from the Intent Issuer AS and the `status` claim
   {{I-D.ietf-oauth-status-list}} is present, the PDP MUST retrieve and
   validate the referenced Status List Token to ensure the Intent Token's
   status bit is active prior to granting access.
3. **Proof-of-Possession & Optional ADP Chain Verification:**
   * **Without ADP:** Verify that the caller presents valid cryptographic
     Proof-of-Possession (e.g., valid {{RFC9449}} DPoP proof or {{RFC8705}}
     mTLS certificate) matching the `cnf` claim of the Intent Token.
   * **With ADP (`actor_token_type` = `...:adp`):**
     a. Verify the ADP's `typ` is `"adp+jwt"`, `exp` is valid and does not
        exceed the Intent Token's `exp`, and `parent_jti` equals the Intent
        Token's `jti`;
     b. Verify the ADP's JWS signature using the Agent Proxy public key bound
        in the parent Intent Token's `cnf` claim; and
     c. Verify that the caller presents valid cryptographic Proof-of-Possession
        matching the Execution Agent key bound in the **ADP's** `cnf` claim.
4. **Approval Context Enforcement:** Inspect `intent.approval_context`. If the
   AS/PDP does not support the value, it MUST reject the Intent Token. An
   AS/PDP that does not implement the extension profile for
   `"device_attested_instruction"` does not support that value. If the
   value is `"attested_instruction"` and the requested operation requires
   resource owner consent under AS/RO policy, the AS/PDP MUST NOT silently
   issue an access token; it MUST either reject the exchange or trigger step-up
   user confirmation ({{step-up-flow}}).
5. **Deterministic Hierarchical Subsumption Check:** Verify that the requested
   `resource`, `scope`, and `authorization_details` are a strict subset of the
   Intent Token's `authorization_details` upper-bound envelope — and, when an
   ADP is present, satisfy the three-tier attenuation invariant:
   `Requested RAR <= ADP RAR <= IntentT RAR`. Any request exceeding target
   `locations`, `actions`, or parameter constraints at any tier MUST be
   rejected with `invalid_target` or `insufficient_scope`.
6. **Stateful Cumulative Ledger Check:** For quantitative constraints (e.g.,
   `cumulative_max_amount`, maximum API call counts), the AS/PDP MUST maintain
   atomic state indexed by `intent.intent_id`. The AS/PDP MUST verify that the
   sum of previously granted (or settled) amounts under `intent_id` plus the
   current request does not exceed the upper-bound limit (nor the ADP's
   delegated cap, if applicable), atomically reserving or deducting the quota
   before issuing the DAT.
7. **Return-to-User Step-Up Check:** Evaluate whether any requested action or
   parameter matches `return_to_user_actions` in the Intent Token's
   `authorization_details` or local RO step-up policy. If matched, execute the
   step-up flow in {{step-up-flow}} before issuing a DAT.

### Cross-Domain Subject Mapping

When an AS or PDP accepts an Intent Token issued by a distinct upstream Intent
Issuer (`iss` != local AS URI), the AS/PDP MUST NOT blindly treat `sub` as a
local user identifier. It MUST authenticate the trust relationship with `iss`
and map the `(iss, sub)` pair to a local resource owner account according to
explicit federation policy.

An AS or PDP that has no local account for the End User, and
whose policy requires only that an End User authenticated by the
Intent Issuer stands behind the mandate, MAY accept the Intent
Token without mapping the `(iss, sub)` pair, after authenticating
its trust relationship with `iss`. The Intent Issuer SHOULD then
issue each such AS or PDP its own Intent Token carrying a pairwise
`sub`, as in Section 8 of {{OpenID.Core}}, so that the `sub` alone
does not let them correlate the End User and only the Intent Issuer
can relate the `sub` to the End User. A single Intent Token listing
several ASs or PDPs in `aud` carries one `sub` and cannot be pairwise.
The `intent_id` and `cnf` values stay the same across the Intent
Tokens for one task, which lets ASs or PDPs that compare them link
those requests to one End User.

### Separation of Deterministic Enforcement from Advisory Semantic Checks

An AS or PDP MAY additionally employ heuristic or AI-assisted semantic
evaluators to assess whether a concrete API call aligns with
`intent.display_summary`. However, such semantic checks are strictly
**advisory** (e.g., capable of flagging anomalies or triggering step-up human
confirmation) and MUST NOT override or relax the deterministic RAR subsumption
and cumulative ledger checks defined in Steps 5 and 6 above.

## Dynamic Return-to-User Step-Up Flow {#step-up-flow}

Even when an End User has approved a broad task envelope upfront (e.g.,
searching flights and booking up to $2,000), enterprise RO policy or user
preference often requires human-in-the-loop confirmation right before
irreversible or high-impact actions (e.g., `confirm_purchase` or `cancel`) are
executed with concrete runtime parameters.

When Step 7 of {{validation-rules}} triggers a return-to-user requirement
(Steps K, L, and M in {{fig-arch}}):

1. **Suspend Silent Issuance (Step K):** The PDP/AS MUST NOT immediately issue
   the Downstream Access Token.
2. **Select the Confirmation Channel by `approval_context` (Step L & M):**
   * **`explicit_consent_ui`:** The End User authenticated at the AS when the
     Intent Token was issued. The AS MAY use either mode below.
     * **Backchannel Mode (RECOMMENDED for Autonomous Agents):** If the PDP/AS
       supports asynchronous user confirmation (such as OAuth 2.0 Client-Initiated
       Backchannel Authentication, CIBA {{RFC9436}}, or an internal PDP-to-AS
       backchannel notification API), the PDP initiates a step-up confirmation
       request to the AS referencing `intent_id` and the exact narrowed
       `authorization_details` (e.g., "Confirm purchase of Flight NH105 for
       $845.00 USD"). Once the End User approves on their authentication device,
       the PDP completes the token exchange (or resolves a polling interval) and
       issues a single-use or ultra-short-lived `DAT` bound exclusively to those
       confirmed parameters.
     * **Interactive Redirect / Error Signaling Mode:** The PDP/AS returns an
       OAuth error response (such as `interaction_required` alongside an
       `authorization_uri` or ticket) instructing the Agent Proxy to direct the
       End User back to the AS confirmation UI before retrying the Token
       Exchange.
   * **`attested_instruction`:** The AS has not authenticated the End User for
     this intent. The AS has not yet identified which account belongs to the
     End User and so has no account to address a backchannel request to.
     The AS also cannot bind an approval to the person the Host attested.
     * The AS MUST NOT relay the confirmation through the Agent Proxy or the
       Host. A confirmation returned by the Host carries no more assurance than
       the original attestation (see Forged Host Attestation vs. Explicit User
       Consent).
     * The AS MUST use Interactive Redirect / Error Signaling Mode. The End User
       authenticates at the AS and confirms the narrowed `authorization_details`
       in the AS confirmation UI.
     * After the End User has authenticated, the AS MAY use Backchannel Mode for
       later step-ups under the same `intent_id`.
     * A `login_hint` or `binding_message` supplied by the Agent Proxy MAY help
       the AS locate the End User's account. The AS MUST NOT treat either as
       authentication of the End User.
3. **Asynchronous Tasks:** If an Intent Token carries
   `approval_context: "attested_instruction"`, a non-empty
   `return_to_user_actions`, and `interaction_mode: "asynchronous"`, and the AS
   has no backchannel to the End User, the AS MUST reject the Intent Token with
   `interaction_required` when it is first presented (in the PAR of Pattern B or
   the first Token Exchange). The AS MUST NOT accept the token and fail later at
   Step K.
   
   This rule does not cover `approval_context: "device_attested_instruction"`.
   How an AS confirms an asynchronous task in that mode is left to the
   extension profile that defines it (see Section 3.2).

## Downstream Access Token Requirements{#dat-requirements}

Downstream Access Tokens (`DAT`s) minted from an Intent Token:

* MUST have a short lifetime (typically seconds to a few minutes) sufficient
  only for the immediate API call;
* MUST be audience-restricted (`aud`) to the single target Resource Server
  indicated in `resource`;
* SHOULD be sender-constrained (e.g., via DPoP {{RFC9449}}) to the Execution
  Agent's key; and
* SHOULD include provenance claims (such as `intent_id` or `act` claim chains
  per {{RFC8693}}) for end-to-end audit correlation at the Resource Server,
  without requiring the Resource Server to parse or validate the Intent Token
  itself.
* MAY include a `task_basis` claim as defined in
  {{I-D.cadena-oauth-task-basis}}, when the deployment requires Resource
  Servers to distinguish how the task was initiated. If present,
  `task_basis` MUST be derived by the AS/PDP from
  `intent.approval_context` as follows: `explicit_consent_ui` maps to
  `"human"`; `attested_instruction` maps to `"agent"`. This version does
  not define a mapping for `device_attested_instruction`; that mapping is
  left to the extension profile defining that approval mode (see
  Section 3.2). A Resource Server MUST NOT treat an absent `task_basis` as
  `"human"`, and MUST use a present `task_basis` only to tighten, not
  relax, its authorization checks.

The authorization-level distinction remains at the AS/PDP (see
{{validation-rules}}, Step 4 and Step 7). `task_basis` on a DAT is not a
substitute for those checks and MUST NOT be used by a Resource Server to
re-perform authorization decisions. Its purpose is limited to Resource
Server-local audit tiering and risk policy on an already-authorized
request.

# Security Considerations

## Prompt Injection and Confused Deputy Mitigation

If an Execution Agent processes untrusted third-party content (e.g., a
malicious webpage or email containing indirect prompt injection), the agent's
reasoning loop may attempt to exfiltrate data or invoke unauthorized tools.
Because the Execution Agent only holds an Intent Token (and optionally a
further restricted ADP) bounded to the original task's `authorization_details`
ceiling — and cannot mint Downstream Access Tokens outside that envelope — the
AS/PDP deterministically blocks any out-of-bounds tool call, while
`return_to_user_actions` ensures irreversible actions within bounds still
require human confirmation of exact runtime targets.

## Forged Host Attestation vs. Explicit User Consent

A compromised or malicious conversational host might attempt to fabricate an
Intent Token claiming the user asked for a sensitive action. Distinguishing
`"attested_instruction"` from `"explicit_consent_ui"` ensures that downstream
Authorization Servers and PDPs never mistake an upstream host's prompt
attestation for authenticated resource owner consent when high-privilege
resources are requested.

## Sub-Agent Key Compromise and Least-Privilege ADP Attenuation

Splitting the client architecture into an Agent Proxy (`Key 1`) and transient
Execution Agents (`Key 2`) limits blast radius. Because an Execution Agent
never possesses `Key 1`, it cannot use the raw Intent Token directly nor mint
new ADPs for lateral movement; compromise of `Key 2` exposes at most the
narrowly attenuated subset and short expiration window granted in that single
ADP.

## Quantitative Exhaustion ("Salami Slicing")

Without stateful tracking at the AS/PDP, an agent holding an Intent Token with
a ceiling of $2,000 could perform five separate Token Exchanges for $500 each,
exceeding the user's mandate. Normative enforcement of a stateful ledger
keyed by `intent.intent_id` ({{validation-rules}}, Step 6) prevents
multi-exchange quota exhaustion. In deployments with multiple distributed PDPs,
PDPs MUST coordinate quota consumption against a shared atomic state store or
restrict a given `intent_id`'s quantitative budget to a single authoritative
PDP.

## Revocation and Emergency Kill-Switch

Users and enterprise Resource Owners MUST be able to terminate an autonomous
agent's ongoing task immediately. Authorization Servers SHOULD support
{{RFC7009}} Token Revocation for Intent Tokens and publish revocation state via
OAuth Status Lists {{I-D.ietf-oauth-status-list}} when external PDPs are
deployed. Upon revocation of an Intent Token or `intent_id`:

1. The AS MUST immediately mark the Intent Token's index as revoked in its
   local ledger and published Status List;
2. PDPs MUST set short caching TTLs on Status List Tokens proportionate to the
   risk profile of downstream actions so that subsequent Token Exchange
   requests (and any derived ADPs referencing `parent_jti`) are promptly
   rejected; and
3. Short lifetimes on already-issued Downstream Access Tokens bound the
   residual exposure window.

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
* **Preventing Cross-Domain Correlation:** When utilizing the 
  `device_attested_instruction` approval mode (Section 3.2), the approval 
  artifact and whatever key or attestation verifies it MUST NOT carry any 
  value common to two approvals from the same device that reach ASs or PDPs 
  in different trust domains. A single global device key or an attestation 
  certificate unique to the device would allow ASs to correlate the End User, 
  undermining the privacy protections of the pairwise `sub`. Implementations
  MUST use a unique key or key pair and domain-scoped attestation 
  per AS or PDP trust domain. This aligns with the privacy model of 
  WebAuthn {{WebAuthn}}, which scopes each credential strictly to one 
  Relying Party.
* **`task_basis` Exposure:** Carrying `task_basis` in a DAT reveals to
  the Resource Server whether the End User was directly involved in
  initiating the task. Deployments should carry it only where that
  distinction is needed for Resource Server policy, and should assess
  whether the distinction between `explicit_consent_ui` and
  `attested_instruction` creates an unacceptable side channel across
  Resource Servers.
  
# IANA Considerations

## OAuth URI Registrations

This document requests registration of the following URNs in the "OAuth URI"
registry under `urn:ietf:params:oauth:token-type:`:

* `urn:ietf:params:oauth:token-type:intent_token` — Indicates an Intent Token
  as defined in this document.
* `urn:ietf:params:oauth:token-type:adp` — Indicates an Agent Delegation Proof
  (ADP) as defined in {{adp-format}} of this draft.

## Media Type Registration

This document requests registration of the `application/intent+jwt` and
`application/adp+jwt` media types in the "Media Types" registry, along with
corresponding JSON Web Token Claims (`intent`, `parent_jti`) in the "JSON Web
Token Claims" registry (to be completed in a future revision).

--- back

# Acknowledgements

The inspiration for the "Intent Token" came from addressing gap 3.1 "authorization context gap" in the Use case and gap analysis. 

The authors would like to thank Steve Tout, Karl McGuinness, M.Thumilan, Yaron Sheffer, KARTHIK RAMPALLI, Yawei Su, and Marc Miro i Rierola for commenting, contributing and providing feedback on this draft.
