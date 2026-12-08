# AI Spirit

AI Spirit is a personal assistant that runs on your own Windows PC.
Your notes, documents and (read-only) mail stay in a local vault on your computer.
For each task it picks the best AI you have available: a small local model, or a cloud AI such as Claude, Gemini, Groq or OpenRouter.
Cloud AIs only get the question, with personal details masked first. Your data stays at home.
A phone app (Android, iPhone) pairs with your PC by scanning a QR code.

**Free beta · Windows only for now · Download: https://get-ai-spirit.com**

---

## Why developers might like it

- **A real, connected test bed.** Spirit is already wired to a local vault, files, read-only mail, PC control and a paired phone. If you build agents or MCP servers, you can test them against a working assistant instead of a toy demo.
- **MCP both ways.** Spirit runs its own MCP server, so Claude Desktop or your own agent can use its tools (search the vault, read files, write drafts, control the PC with a confirmation step for risky actions). Spirit can also use other MCP tools.
- **Local privacy by design.** The vault lives on your disk. Cloud AIs receive the question, not your files. Private entries never leave your PC.
- **A hybrid brain.** Spirit decides per task which AI to use (your Claude subscription, free Gemini, Groq, OpenRouter, or a small local model), so you can see how routing behaves with real tasks.

## Quick start

1. Download the Windows installer from **https://get-ai-spirit.com** and run it.
   Windows may show a blue box "Windows protected your PC" (SmartScreen). Click **More info**, then **Run anyway**.
   Why: the installer is code-signed, but Spirit is new and Windows hasn't seen many downloads of it yet. The warning goes away as more people install it.
2. Open AI Spirit. It sets itself up; there is nothing to configure.
3. Optional: install the phone app and scan the QR code shown on your PC to pair it.

That's it. Spirit starts learning how you work and what you need.

## Write rules with us

Spirit follows a local **rulebook**. It decides, for example, which knowledge may be shared at which level (everything / friend / acquaintance / work), how Spirit answers, and how notes get sorted. The rulebook grows while Spirit helps people: a cloud AI may propose *general* rules (never personal data), and Spirit applies them locally.

We want outside developers to write **rule packs**:

- **Sharing rules** – which kind of knowledge may be shared at which level
- **Behaviour rules** – tone, how many questions to ask, what never to say
- **Sorting rules** – where notes, receipts or documents belong

A rule pack is a small folder with a `pack.json` and a short `README.md`. See:

- [`rule-packs/_format.md`](rule-packs/_format.md) – the proposed format
- [`rule-packs/basic-sharing/`](rule-packs/basic-sharing/) – example sharing pack
- [`rule-packs/polite-tone/`](rule-packs/polite-tone/) – example behaviour pack
- [`rule-packs/no-device-names/`](rule-packs/no-device-names/) – example behaviour pack
- [`CONTRIBUTING.md`](CONTRIBUTING.md) – how to submit a pack

**We review every pack before it ships to all users.** Packs are checked for privacy, quality and simplicity. Contributors are credited in the changelog and inside the app.

## We're building the team

AI Spirit is a young startup and we are currently building the team. Independent developers are very welcome, whether you want to write a few rule packs, test your MCP server against Spirit, or work with us more closely.

If that sounds like you, email **support@get-ai-spirit.com** with a short note and a link to something you built. See [`TEAM.md`](TEAM.md).

## Honest limits

- **Beta.** Expect rough edges. Some features are still in progress.
- **Windows only for now.** The phone apps need a Windows PC to pair with.
- **Developer mode for testing rule packs is coming in the next beta.** Until then you can write and review packs, but not load them yourself.
- **The rule-pack format is a proposal.** It may change based on your feedback.
- **Cloud AIs need your own access.** Spirit can work with a small local model alone, but deeper tasks work best with a cloud AI you already have.

## Security

Please report vulnerabilities privately to **support@get-ai-spirit.com**, not as public issues. See [`SECURITY.md`](SECURITY.md).

## License and trademarks

The rule packs and documentation in this repository are released under the [MIT License](LICENSE).

The AI Spirit software itself is proprietary and is not part of this repository. "AI Spirit" and the AI Spirit logo are trademarks of 710 Seven Ten Co., Ltd. and are not licensed under the MIT License.

Maintained by 710 Seven Ten Co., Ltd. (Thailand) · [get-ai-spirit.com](https://get-ai-spirit.com)
