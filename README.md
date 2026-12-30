# RepoMind

Explain an unfamiliar codebase through evidence-backed module maps, runtime flows and onboarding guidance. English and Persian agent skill.

## Quick start

Place the repository in a directory named `repomind` under the skills directory supported by your agent. For a project using the `.agents/skills` layout, run from its root.

```sh
git clone https://github.com/soheiltaherpoor/repomind.git .agents/skills/repomind
```

Select the skill in your host or use its explicit invocation syntax.

```text
$repomind Explain how a background invoice job travels from the API to persistent storage.
```

Ask in English or Persian. For a Persian response with English deliverables, specify those choices in the request. Keep repository documentation in English. The skill works without a hosted service or other skills. Agent features and tool permissions depend on your host.

## Expected deliverables

| Step | Focus | Output |
| --- | --- | --- |
| 1 | Inventory | Inventory of languages and launch units with paths |
| 2 | Execution | Sequence diagram annotated with source references and gaps |
| 3 | Data | Data map and service dependency table |
| 4 | Operations | Setup guide with prerequisites, environment variable names and test paths |
| 5 | Handover | Onboarding walkthrough and evidence-backed improvement list |

### Example decision

A route may enqueue a job while a different service writes the invoice. Identify the registered worker and the persistence call separately.

**Acceptance check** — A queue declaration without a running consumer is documented as an unresolved operational dependency.

A dependency in a manifest is a clue, not proof it runs in production.

## Offline utility

Trace dependencies from a known entry in a declared module graph. Cycles terminate. Unmapped external names remain visible.

Run from this repository with Python 3.10 or newer. Only the standard library is required. The helper reads one local file and prints JSON. It never invokes an agent, deploys changes or sends data over the network.

```sh
python3 -I scripts/check.py --self-test
python3 -I scripts/check.py --example
python3 -I scripts/check.py --input /path/to/input.json
```

Sample input

```json
{
  "modules": [
    {
      "id": "api",
      "uses": [
        "queue"
      ]
    },
    {
      "id": "queue",
      "uses": [
        "db"
      ]
    },
    {
      "id": "db",
      "uses": []
    }
  ],
  "entry": "api"
}
```

Expected result

```json
{
  "reachable": [
    "api",
    "db",
    "queue"
  ],
  "unmapped": []
}
```

Use synthetic or redacted records. Keep input under 2 MB. Record collections support up to 2,000 entries. A successful exit means the utility computed a result. Inspect the result for gaps before making a decision.

## Verification and integration

1. Run the self-test and reproduce the example result.
2. Repeat the sample request in Persian. Check that the explanation follows the user's language, identifiers stay stable and unverified items are visible.
3. Remove a required evidence source. The agent should describe the limitation and continue independent work without inventing an outcome.

[Skill instructions](SKILL.md) · [Local utility](scripts/check.py)

Optional handoffs to [`$architect`](https://github.com/soheiltaherpoor/architect) · [`$codedoctor`](https://github.com/soheiltaherpoor/codedoctor) · [`$docforge`](https://github.com/soheiltaherpoor/docforge) · [`$projectmemory`](https://github.com/soheiltaherpoor/projectmemory). Integrations depend on the capabilities available in your host.

## Changelog

**1.0.0** — Initial release with bilingual agent instructions, domain workflow, worked example and offline checks.
