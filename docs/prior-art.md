# Prior Art and Related Work

Non-normative. Last reviewed 2026-12-03. This is the maintainer's comparison, not a complete survey or a legal or patent search. Corrections are welcome through the issue tracker.

## How is Governed Objects different?

Authorization engines such as OPA, Cedar or OpenFGA answer "is this allowed?". Governed Objects specifies what must be true of the business record around that answer (stable identity, accepted state, version checks, and a complete ordered history), as a written contract with a test suite that you can implement with those engines inside.

Portability is the point, even when only one application uses the record: its meaning, rules and history are designed to outlast the application, vendor or runtime that operates it.

It is an early experimental draft, with two separately written runtimes, both by the specification's maintainer, and no server, identity layer or normative interchange format yet.

## Summary

| Related work | Mainly governs | Where it is ahead | Possible relationship |
|---|---|---|---|
| Open Policy Agent | policy decisions | maturity, policy language | evaluator inside a runtime |
| Cedar | authorization decisions | formal verification, analysis | evaluator inside a runtime |
| Zanzibar, OpenFGA, SpiceDB | relationship-based permissions | scale, consistency | evaluator inside a runtime |
| XACML | policy format and architecture | ratified standard | alternative evaluator |
| Solid | web resource storage and access | wire protocol, identity | storage behind a runtime |
| Hyperledger Fabric | shared state among separate parties | consensus, tamper evidence | alternative approach |
| Event stores, CloudEvents | events | production maturity | history storage, notifications |
| FHIR, OpenTravel | domain data and messages | adoption, domain depth | source of type shapes |
| Apache Ossie | meaning of data | ecosystem, richer modelling | meaning layer alongside |
| Temporal, BPMN | processes | durable execution, notation | drives operations |
| MCP and MCP gateways | tool calls | works with existing systems today | front door |
| Palantir Foundry Ontology | objects and actions in a platform | mature product | related commercial approach |

None of the possible relationships has been built or tested.

## Authorization engines and policy standards

**[Open Policy Agent](https://www.openpolicyagent.org/docs)** is a general-purpose policy engine that separates policy decisions from enforcement. It is far more mature, and it has a real policy language. Governed Objects specifies authorization outcomes, not a policy language, so an engine like this can make the decisions inside a runtime.

**[Cedar](https://docs.cedarpolicy.com/)** is an authorization policy language: given a principal, action, resource and context, it returns allow or deny. It is far ahead on assurance, with a [formally verified specification](https://www.cncf.io/projects/cedar/) and support for automated analysis. The Governed Objects specification names Cedar as a mechanism that may satisfy its authorization semantics.

**[Zanzibar](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/)**, and systems it inspired such as **[OpenFGA](https://openfga.dev/docs/fga)** and **[SpiceDB](https://authzed.com/docs/spicedb/getting-started/discovering-spicedb)**, compute permissions from relationships, and are far ahead on scale and consistency. In Governed Objects, relationships are part of the record itself, versioned and kept in its history. Replication and relationship-dependent authorization are outside the current draft.

**[XACML](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html)** is an OASIS standard for a policy language and an enforcement and decision architecture. Commentators have attributed its limited adoption to [verbosity and tooling](https://www.manning.com/preview/authorization-in-action/chapter-8) and to [the cost of retrofitting existing applications](https://raysinnema.blog/2013/05/08/is-xacml-dead/). The second is a real risk for this project too. The **[AuthZEN Authorization API](https://openid.net/specs/authorization-api-1_0.html)** standardizes how an application asks a decision point, and is a candidate way to connect engines.

## Data, history and shared state

**[Solid](https://solidproject.org/TR/protocol)** is the closest in motive: data that is independent of the applications using it. It defines a web protocol, identity and access control, which Governed Objects does not. Governed Objects concentrates on business lifecycle states, the rules for permitted change and a complete ordered history of accepted changes, which the Solid Protocol does not specify.

**[Hyperledger Fabric](https://hyperledger-fabric.readthedocs.io/en/latest/whatis.html)** and other permissioned ledgers also apply shared rules to shared state with [versions and history](https://hyperledger-fabric.readthedocs.io/en/latest/ledger/ledger.html). Fabric adds consensus, endorsement policies and cryptographic identity. Governed Objects has no consensus and no chain: one authority holds each object's history, and you have to trust whoever runs it. If the parties cannot, a ledger is the better fit.

**Event stores** such as [KurrentDB](https://docs.kurrent.io/server/v26.2/quick-start/) offer ordered streams and [concurrency checks](https://docs.kurrent.io/clients/dotnet/v1.4/appending-events.html) in production. [CloudEvents](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md) describes a common format for event metadata. Governed Objects says which changes count as accepted history and requires authority before them. Event sourcing is permitted, not required.

**[Verifiable Credentials](https://www.w3.org/TR/vc-data-model-2.0/)** make claims tamper-evident and their issuer cryptographically verifiable. They offer identity and integrity that Governed Objects does not yet have. A credential is a claim, not a changing record with a lifecycle.

## Shared meaning

**[FHIR](https://hl7.org/fhir/R5/overview.html)** in healthcare and **[OpenTravel](https://opentravel.org/)** in travel define domain data and messages, with adoption and depth this project does not have. Governed Objects is domain-neutral and complements them.

**[Apache Ossie (incubating)](https://ossie.apache.org/)** is a vendor-neutral specification for semantic layers and ontologies, with broad industry participation. It describes what data means. As of the review date, its [ontology document](https://github.com/apache/ossie/blob/main/ontology/ontology.md) defines concepts, relationships, constraints and derivations, but not actions, lifecycle, authorization or record history. Its [roadmap](https://github.com/apache/ossie/blob/main/ROADMAP.md) includes governance topics and may change that picture. The two look complementary: shared meaning on one side, governed change on the other.

## Processes, agents and platforms

**[Temporal](https://docs.temporal.io/temporal)** runs durable workflows, and **[BPMN](https://www.omg.org/spec/BPMN/)** describes processes. Governed Objects governs the record that many processes may change, and offers no durable execution.

**[Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)** connects AI models to tools. It recommends a human in the loop and leaves access control to servers. Gateway products add per-tool policy and approvals, and work with existing systems today. A gateway governs the call; Governed Objects governs the record, so the same rules apply to a person, an application or an agent going through the runtime. Anything that writes to an underlying system directly bypasses both. This project does not yet provide an MCP server.

**[Palantir Foundry Ontology](https://www.palantir.com/docs/foundry/action-types/overview)** has [action types](https://www.palantir.com/docs/foundry/action-types/submission-criteria) that govern edits to typed objects, with an [action log](https://www.palantir.com/docs/foundry/action-types/action-log). It is conceptually close and far more mature as a product. Governed Objects is an open specification intended to work independently of any one vendor's platform.

## Other "governed object" language

Other independent efforts, including research-stage and patent-pending work, use similar "governed object" language. Governed Objects is an Apache-2.0 specification with two implementations and an open conformance suite.

## What Governed Objects does not yet do

- **Identity:** no cryptographic or other binding of actors. Runtimes rely on the host to establish who is calling.
- **Encoding:** no normative wire or interchange format, so moving objects between runtimes needs out-of-band agreement.
- **Policy:** no portable policy language.
- **Handoff:** a declared single-authority handoff only, with no fencing or source-retirement protocol.
- **Federation:** no replication, multi-master operation, history merge or multi-object transactions.
- **Operations:** no server and no tamper evidence.
- **Assurance:** the conformance suite is self-attested, covers Core only and does not exercise concurrent requests. There is no independent implementation. The runtimes' READMEs list their known limits.

See [Open Questions](../spec/v0alpha1-draft2.2/open-questions.md).

---

Product and project names belong to their owners. Mention does not imply affiliation or endorsement.
