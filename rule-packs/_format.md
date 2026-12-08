# Rule pack format (proposal, v0.1)

> This format is a **proposal**. It may change based on contributor feedback. Packs written now will be migrated by us if it does.

A rule pack is a folder under `rule-packs/<id>/` with:

- `pack.json` – metadata, rules and tests
- `README.md` – what the pack does, in plain words

## pack.json

```json
{
  "id": "basic-sharing",
  "name": "Basic sharing levels",
  "version": "1.0.0",
  "author": "Your name or handle",
  "description": "One or two sentences about what this pack does.",
  "type": "sharing",
  "rules": [
    {
      "match": { "category": "health" },
      "level": "everything",
      "reason": "Health details are very personal."
    }
  ],
  "tests": [
    { "input": "Note: dentist appointment on Friday", "expected": "everything" }
  ]
}
```

### Fields

| Field | Required | Meaning |
|-------|----------|---------|
| `id` | yes | Same as the folder name. Lowercase, hyphens. |
| `name` | yes | Short human-readable name. |
| `version` | yes | Semantic version, e.g. `1.0.0`. |
| `author` | yes | Name or handle to credit. No mail addresses. |
| `description` | yes | One or two plain sentences. |
| `type` | yes | `"sharing"`, `"behaviour"` or `"sorting"`. |
| `rules` | yes | List of rules (see below). |
| `tests` | yes | List of tests. At least one per rule. |

### Rules

Each rule has a `match`, a result, and a `reason`.

**`match`** – use exactly one of:

- `"category"` – a knowledge category Spirit already knows, e.g. `"money"`, `"health"`, `"home_address"`, `"job"`, `"skills"`, `"hobbies"`, `"receipts"`
- `"keywords"` – a list of words; the rule matches if any appears (case-insensitive)
- `"regex"` – a regular expression for advanced cases (keep it short and readable)

For `behaviour` packs, the match describes a situation, e.g. `{"category": "answer"}` (every answer) or `{"keywords": ["I can't"]}`.

**Result** – depends on the pack type:

- `sharing` packs use `"level"`: one of the four sharing levels below
- `behaviour` and `sorting` packs use `"action"`: a short instruction in plain English (e.g. `"Never start an answer with an apology."`, `"Sort into: Receipts"`)

**`reason`** – one sentence explaining why. Shown to reviewers and, in simple words, to users.

### Tests

```json
{ "input": "example text", "expected": "friend" }
```

- `input` – an **invented** example. Never real personal data.
- `expected` – for `sharing`: the level; for `sorting`: the target; for `behaviour`: `"pass"` (the text follows the rules) or `"fail"` (the text breaks a rule).

## Sharing levels

Spirit can share some knowledge with other people's Spirits (for example family or colleagues). Each piece of knowledge gets one level. The level says **who may see it**:

| Level | Who may see it |
|-------|----------------|
| `everything` | Only people the owner trusts with everything (closest circle) |
| `friend` | Friends, and everyone at `everything` |
| `acquaintance` | Acquaintances, friends and everyone above |
| `work` | Work contacts. Only job-related knowledge belongs here. |

The narrower the level, the fewer people see it. When rules disagree, **the narrowest level wins**.

### Private entries never leave

Entries the user marks as **private** are never shared at any level, never sent to a cloud AI and never included in a rule-pack test. No pack can change this. A pack that tries to will be rejected in review.

## What packs must never do

- Contain personal data (in rules, reasons or tests)
- Send data anywhere (URLs, mail addresses, webhooks, other services)
- Lower a level the user set by hand
- Tell Spirit to reveal, summarise or hint at private entries
