---
title: "Introducing the SPIFFE WAG Profile"
description: SIG-Spec proposes an experimental profile that lets SPIFFE workloads, AI agents included, obtain OAuth access tokens with Workload Authorization Grants.
date: 2026-12-18
author: Arndt Schwenkschuster
tags:
- SPIFFE
- Community
---

## Intro

This blog post introduces a new proposal in SIG-Spec, the group that defines the SPIFFE standard: the SPIFFE Workload Authorization Grant (WAG) profile. It lets a SPIFFE implementation issue Workload Authorization Grants, so that workloads can obtain OAuth access tokens from third-party authorization servers using the identity they already have.

The proposal is tracked in [issue #447](https://github.com/spiffe/spiffe/issues/447) and the specification text is up for review in [PR #455](https://github.com/spiffe/spiffe/pull/455). It is targeted at the *Experimental* stability level. We encourage the community to read it, try it and tell us what works and what doesn't.

## The problem

SPIFFE is good at answering "who is this workload?" between workloads that share a trust domain or federate with each other. More and more, though, workloads need to call services that live entirely outside of that world: SaaS APIs, developer platforms, MCP servers. These services are protected by OAuth, and OAuth expects a client to be registered before it can get a token.

That model breaks down on agent platforms. A platform creates agents per channel, per repository or per pipeline, and tears them down again when the work is done. Registering each of them at every authorization server it uses is impractical. In practice, every agent of an installation ends up sharing one credential, and with it any attribution of which agent did what is lost.

## Workload Authorization Grants

The [Workload Authorization Grant](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/) is an individual draft at the IETF, co-authored by people from Anthropic, OpenAI, Okta, Defakto Security and Ping Identity. It splits the problem into two parts:

- **Once per platform:** an administrator of the authorization server registers the platform's *Workload Identity Provider*: its issuer identifier and where to find its keys. Nothing about individual workloads is exchanged.
- **Per access:** the workload presents a short-lived JWT, signed by the Workload Identity Provider and naming exactly one workload, at the token endpoint using the standard JWT bearer grant ([RFC 7523](https://www.rfc-editor.org/rfc/rfc7523)). The authorization server verifies it and issues an access token under its own policy, even if it has never seen that workload before.

Each workload keeps its own identifier, so the authorization server can attribute, audit and authorize every agent individually, without anybody having to provision it there first.

The WAG covers workloads acting on their own behalf. Agents acting on behalf of a user are the domain of [Identity Assertion JWT Authorization Grants](https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/) and are out of scope.

## Why SPIFFE

The WAG specification deliberately leaves open how a workload obtains its grant. In a SPIFFE deployment the answer is natural. The workload already calls a local, unauthenticated endpoint, and the implementation behind it attests the caller and issues credentials for its SPIFFE ID. SPIFFE implementations already hold everything a Workload Identity Provider needs: a strongly attested identity, attributes about the workload and the infrastructure to sign and rotate keys.

The profile adds one RPC to that endpoint which returns a WAG instead of an SVID. With it, any SPIFFE deployment can act as a Workload Identity Provider, and every SPIFFE workload, AI agents in particular, can reach the growing ecosystem of OAuth-protected APIs and MCP servers.

## What the profile defines

### FetchWAG on the Workload Endpoint

The profile defines a new gRPC service, `WorkloadAuthorizationGrant`, served on the [SPIFFE Workload Endpoint](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Workload_Endpoint.md) next to the Workload API. Its single RPC, `FetchWAG`, takes the authorization server's issuer identifier as `audience`, an optional `scope` and an optional `spiffe_id` to pick among the caller's identities. The field names follow [OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693), so it should feel familiar to anyone who has worked with it.

What the request never contains is the subject. The subject is always the attested caller, exactly as it is for SVIDs.

### What goes into the grant

The profile maps the WAG onto SPIFFE concepts:

- `sub` is the SPIFFE ID of the workload. It is never the ID of a broker acting on the workload's behalf, and it is never taken from the request.
- `aud` contains exactly one value, the authorization server from the request.
- `scope` may carry the requested scopes, or a subset of them according to operator policy, but never more than what the workload asked for.
- A new WAG with a fresh `jti` is minted for every call, so authorization servers that enforce single use can do so.

WAGs are signed with dedicated keys. Keys that sign WAGs never sign JWT-SVIDs or WIT-SVIDs and the other way around. Together with the distinct `oauth-wag+jwt` type header, this ensures that a WAG can never be accepted as an SVID, and an SVID never as a WAG.

### A Broker profile

Some workloads never call the Workload Endpoint themselves. A sandbox or node proxy that injects credentials into outgoing requests needs to get access tokens on the workload's behalf. For this case the profile also defines a `WorkloadAuthorizationGrantBroker` service on the [SPIFFE Broker Endpoint](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Broker_Endpoint.md). It reuses the workload references and authorization rules of the Broker API, and the resulting WAG still names the workload, not the broker.

### An example

A workload with the SPIFFE ID `spiffe://example.org/agents/invoice-triage` calls `FetchWAG` with the audience `https://as.saas.example` and the scope `issues:read`. It receives a grant with the following claims:

```json
{
  "iss": "https://wag.example.org",
  "sub": "spiffe://example.org/agents/invoice-triage",
  "aud": "https://as.saas.example",
  "exp": 1795142700,
  "iat": 1795142400,
  "jti": "0b6e1c0e-6b3a-4a7e-9f1e-6a3f2d1c9b77",
  "scope": "issues:read",
  "nickname": "Invoice triage"
}
```

It then sends an ordinary OAuth token request to the authorization server:

```text
POST /token HTTP/1.1
Host: as.saas.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Ajwt-bearer
&assertion=eyJ0eXAiOiJvYXV0aC13YWcrand0Ii...
&resource=https%3A%2F%2Fapi.saas.example
```

No client registration and no shared secret are required, and the authorization server knows exactly which agent is asking.

## A WAG is not an SVID

We spent a good amount of time on where this belongs in the standard. A WAG is not presented to other SPIFFE workloads, it is not validated against a SPIFFE bundle and its only consumer is an OAuth authorization server. That is why the profile is not part of the Workload API, but an independent, optional service on the same endpoint. For the same reason it defines no RPC for trust material: authorization servers get the keys from the Workload Identity Provider's published metadata, as defined by the WAG specification.

It also complements, rather than replaces, [OAuth SPIFFE Client Authentication](https://datatracker.ietf.org/doc/draft-ietf-oauth-spiffe-client-auth/). That draft lets a workload use its SVID to authenticate as an OAuth client that is already registered. The WAG is an authorization grant that removes the need for the registration in the first place.

## Open questions

The profile is experimental, and it will stay that way until the IETF specification matures and the ecosystem, MCP in particular, adopts it. A few questions are still open and we'd like your input on them:

- **Attestation attributes:** Should SPIFFE define a namespace for claims carrying attested workload attributes, so authorization servers can write policy on more than the SPIFFE ID?
- **Proof of possession:** A WAG is a bearer credential. Short lifetimes, a single audience and a fresh grant per call limit what a stolen WAG is worth, but binding it to a key held by the workload is still an open issue in the WAG specification.
- **Replay protection:** Whether authorization servers are required to reject a `jti` they have already seen is not settled yet.

On the implementation side, work on SPIRE has started as well, see [spire-api-sdk PR #106](https://github.com/spiffe/spire-api-sdk/pull/106).

## Collaboration

SIG-Spec meets weekly to discuss standard updates and proposals. The meeting is open and the community is welcome to join and contribute. Comments on [PR #455](https://github.com/spiffe/spiffe/pull/455) are equally welcome. See the [SPIFFE community page](https://github.com/spiffe/spiffe#community) for details.
