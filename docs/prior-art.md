# Prior Art and Related Work

Non-normative. Last reviewed 2026-12-03. This is the maintainer's comparison, not a complete survey or a legal or patent search. Corrections are welcome through the issue tracker.

## How is Governed Objects different?

Governed Objects does not introduce new primitives. Master data management, event sourcing, Kubernetes-style resources and platforms such as Palantir Foundry already provide canonical records, governed changes, version checks and ordered history. The project started from one of those comparisons: Kubernetes applies typed resources, an accepted state and checked changes to infrastructure, and Governed Objects asks what the same discipline looks like for business records.

What Governed Objects attempts is to write those guarantees down as one open, vendor-neutral specification with a test suite, so that different runtimes and applications can provide the same behavior for a business record. Authorization engines such as OPA, Cedar or OpenFGA can make the decisions inside it.

Portability is the point, even when only one application uses the record: its meaning, rules and history are designed to outlast the application, vendor or runtime that operates it. That remains unproven until an independently written runtime takes over a record with its complete history.

It is an early experimental draft, with two separately written runtimes, both by the specification's maintainer, and no server, identity layer or normative interchange format yet.

## Summary

| Related work | What it already does | Where it is ahead | Possible relationship |
|---|---|---|---|
| Master data management | golden records, source cross-references, per-field survivorship, stewardship | mature products, matching, connectors | the closest business analogue |
| Kubernetes, Crossplane | typed resources, desired vs. observed state, version checks, drift repair | wire protocol, production providers | the original design analogy |
| Palantir Foundry Ontology | typed objects, governed actions, action log, writeback | mature product | related commercial approach |
| Event sourcing (Axon, Marten, KurrentDB), Datomic, immudb | checked commands, ordered history, replay, immutability | production frameworks, tamper evidence (immudb) | history implementation |
| HL7 FHIR | versioned resources, version-aware updates, history, provenance | wire protocol, adoption | source of shapes and practice |
| Open Policy Agent, Cedar, Zanzibar family | authorization decisions | maturity, verification, scale | evaluator inside a runtime |
| XACML, AuthZEN | policy and decision-API standards | ratified standards | evaluator interface |
| Solid, AT Protocol | data that outlives apps; AT Protocol migrates accounts between hosts | protocols, identity, real migration | the portability benchmark |
| Macaroons, Biscuit, UCAN | delegation that can only narrow, cryptographically | offline verification | candidate identity and delegation layer |
| Hyperledger Fabric, Daml | shared state with party authority | consensus, multi-party privacy | alternative for distrusting parties |
| OASIS CMIS | vendor-neutral repository contract | ratified standard | earlier attempt at replaceable repositories |
| Temporal, BPMN | processes | durable execution | drives operations |
| MCP, gateways, CaMeL | agent tool calls and isolation | works today; formal isolation (CaMeL) | front door for agents |
| Apache Ossie | meaning of data | ecosystem | meaning layer alongside |

None of the possible relationships has been built or tested.

## The closest analogues

**Master data management** products such as [Informatica MDM](https://www.informatica.com/products/master-data-management.html), [Reltio](https://docs.reltio.com/en/objectives/resolve-potential-matches/potential-matching-at-a-glance/potential-matching-navigation/design-survivorship-rules/survivorship-rules) and [SAP Master Data Governance](https://www.sap.com/products/technology-platform/master-data-governance.html) keep a "golden record" for each customer, product or supplier, [cross-reference it to IDs in other systems](https://docs.reltio.com/en/objectives/model-data/data-modeling-at-a-glance/data-modeling-operation/define-crosswalks-for-data-sources/crosswalks), decide per field which source wins, and route doubtful changes to data stewards. Governed Objects' external observations, provider bindings and canonical authority describe much the same pattern. These products are mature and include matching and connectors that Governed Objects does not attempt. The difference is that Governed Objects specifies the behavior openly, for any runtime, rather than as one product's features.

**[Kubernetes](https://kubernetes.io/docs/reference/using-api/api-concepts/)** gives every resource a type, a resource version for conditional updates, and [admission checks](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/) before changes are persisted. **[Crossplane](https://docs.crossplane.io/latest/managed-resources/managed-resources/)** extends this to external services: a resource records desired state, observes the provider's actual state, binds to the provider's own identifier and can repair drift. This was the original analogy for Governed Objects, which applies the same discipline to business records and adds a complete ordered history and governed relationships.

**[Palantir Foundry Ontology](https://www.palantir.com/docs/foundry/action-types/overview)** has typed objects and links, [action types](https://www.palantir.com/docs/foundry/action-types/submission-criteria) that govern edits, an [action log](https://www.palantir.com/docs/foundry/action-types/action-log), [writeback to external systems](https://www.palantir.com/docs/foundry/action-types/webhooks), and [AI agents that act through governed actions](https://www.palantir.com/docs/foundry/chatbot-studio/tools). It is conceptually very close and far more mature as a product. Governed Objects is an open specification intended to work independently of any one vendor's platform.

## History and change

In **event sourcing and CQRS**, with tools such as [Axon](https://docs.axoniq.io/axon-framework-reference/5.3/commands/command-handlers/), [Marten](https://martendb.io/scenarios/command_handler_workflow.html) and [KurrentDB](https://docs.kurrent.io/getting-started/concepts), a command handler checks a command before events are appended and can reject it, appends can require an [expected version](https://docs.kurrent.io/clients/dotnet/v1.4/appending-events.html), and state is rebuilt by replaying events. Governed Objects writes similar rules into a specification, and allows event sourcing without requiring it. [Datomic](https://docs.datomic.com/datomic-overview.html) keeps an immutable history of facts, and [immudb](https://immudb.io/) adds cryptographic tamper evidence, which Governed Objects does not have. [CloudEvents](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md) describes a common format for event metadata.

**[HL7 FHIR](https://hl7.org/fhir/R5/http.html)** already gives healthcare resources logical identities, version identifiers, version-aware updates, per-resource history and separate [Provenance](https://hl7.org/fhir/R5/provenance.html) records, and servers declare what they support. Servers may choose how much versioning to support. FHIR also has a wire protocol and wide adoption. Governed Objects is domain-neutral and has no wire format; for healthcare, FHIR is the obvious foundation. **[OpenTravel](https://opentravel.org/)** defines travel messages and an object model.

**[HTTP conditional requests](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.2)** already require a server to ignore preconditions when the request would fail for another reason, such as lacking authorization. Governed Objects' disclosure-safe rejection rule addresses a related concern at the level of governed operations: a refusal must not reveal information the requester may not read.

## Authorization and delegation

**[Open Policy Agent](https://www.openpolicyagent.org/docs)** and **[Cedar](https://docs.cedarpolicy.com/)** decide whether a request is allowed; Cedar has a [formally verified specification](https://www.cncf.io/projects/cedar/). **[Zanzibar](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/)** and systems it inspired, such as **[OpenFGA](https://openfga.dev/docs/fga)** and **[SpiceDB](https://authzed.com/docs/spicedb/getting-started/discovering-spicedb)**, compute permissions from relationships at very large scale. Governed Objects specifies authorization outcomes, not a policy language, so any of these can make the decisions inside a runtime.

**[XACML](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html)** standardized a policy language and architecture. Commentators have attributed its limited adoption to [verbosity and tooling](https://www.manning.com/preview/authorization-in-action/chapter-8) and to [the cost of retrofitting existing applications](https://raysinnema.blog/2013/05/08/is-xacml-dead/), a real risk for this project too. **[AuthZEN](https://openid.net/specs/authorization-api-1_0.html)** standardizes how an application asks a decision point.

**[Macaroons](https://research.google/pubs/macaroons-cookies-with-contextual-caveats-for-decentralized-authorization-in-the-cloud/)**, **[Biscuit](https://www.biscuitsec.org/)** and **[UCAN](https://ucan.xyz/specification/)** let delegated authority only narrow, and enforce it cryptographically so it can be checked offline. Governed Objects' delegation profile requires the same narrowing but defines no cryptographic form for it. These are candidates for the identity and delegation layer it lacks.

## Portability and ownership

**[Solid](https://solidproject.org/TR/protocol)** separates data from the applications that use it, with web identities, authentication that identifies both the person and the application, and access control. **[AT Protocol](https://atproto.com/specs/account)** goes further on portability: an account's identity is independent of its host, and its signed [repository](https://atproto.com/specs/repository) can move between independently run servers. Governed Objects has none of this protocol or identity machinery yet. Its focus is business lifecycle states, the rules for permitted change and a complete ordered history of accepted changes.

**[OASIS CMIS](https://docs.oasis-open.org/cmis/CMIS/v1.1/CMIS-v1.1.html)** defined a vendor-neutral contract for content repositories, including types, relationships, permissions and a change log, so applications could work across repositories. It is an earlier attempt at a similar goal for documents.

**[Hyperledger Fabric](https://hyperledger-fabric.readthedocs.io/en/latest/whatis.html)** and **[Daml](https://docs.canton.network/overview/learn/privacy-model)** let parties who don't fully trust each other share state under agreed rules, with consensus or per-party privacy. Governed Objects has one authority per object, and you have to trust whoever runs it. If the parties cannot, these are the better fit.

**[Verifiable Credentials](https://www.w3.org/TR/vc-data-model-2.0/)** make claims tamper-evident and their issuer cryptographically verifiable. A credential is a claim, not a changing record with a lifecycle. **[W3C PROV](https://www.w3.org/TR/prov-dm/)** offers a provenance vocabulary; Governed Objects does not yet define one.

## Meaning, processes and agents

**[Apache Ossie (incubating)](https://ossie.apache.org/)** is a vendor-neutral specification for semantic layers and ontologies. As of the review date, its [ontology document](https://github.com/apache/ossie/blob/main/ontology/ontology.md) does not cover actions, lifecycle, authorization or record history. The two look complementary.

**[Temporal](https://docs.temporal.io/temporal)** runs durable workflows, and **[BPMN](https://www.omg.org/spec/BPMN/)** describes processes. Governed Objects governs the record that many processes may change.

**[Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)** connects AI models to tools and leaves access control to servers; [gateway products](https://docs.digitalocean.com/products/managed-agents/action-gateway/concepts/tool-policies/) add per-tool policy and approvals. **[CaMeL](https://arxiv.org/abs/2503.18813)** keeps untrusted data from changing an agent's control flow. Governed Objects' agent profile is thin: agents act as ordinary actors, their identity is bound outside model output, a proposal grants no authority, and history does not depend on model traces. It governs the record rather than the call, and does not yet provide an MCP server.

## Other "governed object" language

Other independent efforts, including research-stage work, use similar "governed object" language. Governed Objects is an Apache-2.0 specification with two implementations and an open conformance suite.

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
