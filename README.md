# Governed Objects Specification

The Governed Objects Specification defines portable semantics for organization-owned Governed Objects: durable identity, accepted state, relationships, governance, and history that can outlive the applications, providers and runtimes that operate on them. It also defines optional capability profiles and candidate conformance behavior.

**Status:** `v0alpha1 draft2.2` is an Experimental Draft. It is not final, frozen or certified. It does not establish wire-level interoperability or production stability, and the specification itself declares no implementation conformant.

## Quick start

The specification and the runtimes are experimental. This example shows the Python runtime, which is not the specification. It requires Python 3.11 or later.

```sh
pip install governed-objects
```

It defines a type, creates two actors, and performs one accepted and one denied create:

```python
from pathlib import Path

from governed_objects.applications.registry import ApplicationRegistry
from governed_objects.domain.command import CreateObject
from governed_objects.domain.models import Actor, ActorType
from governed_objects.persistence.sqlite import SQLiteStore
from governed_objects.providers.registry import ProviderRegistry
from governed_objects.runtime.runtime import GovernedObjectRuntime
from governed_objects.types.extensions import TypeExtensionRegistry
from governed_objects.types.registry import TypeRegistry
from governed_objects.types.schema import FieldSchema, ObjectTypeDefinition

types = TypeRegistry()
types.register(ObjectTypeDefinition(
    kind="example.widget", initial_state="active",
    states={"active": {}},
    fields={"label": FieldSchema(type="string", required=True)},
    actions={"create": {"requires": ["widget.create"]}},
    read_requires=["widget.read"],
))

store = SQLiteStore(Path(":memory:"))
runtime = GovernedObjectRuntime.configured(
    store=store, type_registry=types, adapters=[],
    extension_registry=TypeExtensionRegistry(), providers=ProviderRegistry(),
    application_registry=ApplicationRegistry(),
)

writer = Actor(id="writer", type=ActorType.SERVICE, capabilities=["widget.create", "widget.read"])
result = runtime.execute(CreateObject("w-1", "example.widget", {"label": "first"}), actor=writer)
print("accepted create:", result.decision, result.object_version)
# accepted create: ALLOW 1

stranger = Actor(id="stranger", type=ActorType.SERVICE)
result = runtime.execute(CreateObject("w-2", "example.widget", {"label": "second"}), actor=stranger)
print("denied create:", result.decision, result.deny_reason)
# denied create: DENY ACTOR_CAPABILITY_MISSING

store.close()
```

To go further, see the [Python runtime](https://github.com/governedobjects/governed-objects-python), the [Go runtime](https://github.com/governedobjects/governed-objects-go) and the [conformance suite](https://github.com/governedobjects/governed-objects-conformance).

## Contents

- [Current revision: v0alpha1 draft2.2](spec/v0alpha1-draft2.2/specification.md) — status, scope, profiles and document map
- [Specification directory overview](spec/README.md)
- [Project principles](PRINCIPLES.md) and [governance](GOVERNANCE.md)
- [Prior art and related work](docs/prior-art.md) (non-normative) — how Governed Objects compares with master data management, Kubernetes, event sourcing, policy engines, data protocols, ledgers and agent tooling

## Related repositories

- Conformance suite (Core): <https://github.com/governedobjects/governed-objects-conformance>
- Python runtime: <https://github.com/governedobjects/governed-objects-python>
- Go runtime: <https://github.com/governedobjects/governed-objects-go>

The runtimes are two separately written implementations by the specification's maintainer. Neither is the specification. Conformance claims follow [TRADEMARKS.md](TRADEMARKS.md) and name the suite version.

## License

The specification is licensed under the Apache License 2.0; see [LICENSE](LICENSE), [NOTICE](NOTICE), [PATENTS.md](PATENTS.md) (patent commitment for implementations of Final versions; no Final version exists yet) and [TRADEMARKS.md](TRADEMARKS.md) (use of the name).

## Proposing changes

Open an issue in this repository's public GitHub tracker. See [Proposing Changes in GOVERNANCE.md](GOVERNANCE.md#proposing-changes) for how proposals are handled. Contribution terms, including the Developer Certificate of Origin sign-off, are in [CONTRIBUTING.md](CONTRIBUTING.md) and the [Contributing section of GOVERNANCE.md](GOVERNANCE.md#contributing). Report security issues as described in [SECURITY.md](SECURITY.md).
