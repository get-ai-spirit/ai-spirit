# Contributing to AI Spirit

Thank you for helping. The easiest way to contribute is a **rule pack**: a small set of plain rules that makes Spirit behave better for everyone.

## How to contribute a rule pack

1. **Fork** this repository.
2. **Add a folder** under `rule-packs/<your-pack-name>/` (lowercase, hyphens, e.g. `rule-packs/receipt-sorting/`).
3. Put two files in it:
   - `pack.json` – the rules and their tests, following [`rule-packs/_format.md`](rule-packs/_format.md)
   - `README.md` – a few lines: what the pack does, why, and an example
4. **Test it locally** in Spirit's developer mode: *Settings › Help › Developer mode* › load pack › run tests.
   > **Coming in the next beta.** Until then, make sure your `pack.json` is valid JSON and that every rule has at least one test. We run the tests for you during review.
5. **Open a pull request.** Describe in one or two sentences what problem the pack solves.

Look at the example packs (`basic-sharing`, `polite-tone`, `no-device-names`) before you start.

## What makes a good pack

- **Small and focused.** One topic per pack. Five clear rules beat fifty vague ones.
- **Simple language.** Spirit is built for people without technical knowledge. Rules should make Spirit simpler to use, never add steps.
- **Tested.** Every rule has at least one test with an invented input and the expected result.
- **Invented examples only.** Never use real names, addresses, phone numbers, mail addresses or any other real personal data.

## Review process

We review **every** pack before it ships to all users. We check:

- **Privacy**
  - no personal data in rules, examples or tests
  - no data exfiltration (no rules that send data to third parties, URLs or other services)
  - no instructions that could leak private entries; **private entries never leave the user's PC**, and no pack can change that
  - no rule that lowers a protection set by the user
- **Quality** – rules do what the README says, tests pass, no conflicts with existing packs
- **Simplicity** – the pack makes Spirit easier to use, not harder

We may edit your pack (wording, merging rules, removing rules) before it ships. If we change something substantial, we tell you in the pull request.

Accepted packs are credited in the `CHANGELOG` and inside the app, under the author name you put in `pack.json`.

## Code of conduct

Be kind, be patient and assume good intent. No harassment, discrimination or personal attacks. Give feedback on the work, not the person. Maintainers may remove comments or contributions that break these rules.

## Security

Please **do not** open public issues for security problems. Report vulnerabilities privately to **support@get-ai-spirit.com**. See [`SECURITY.md`](SECURITY.md).

## License of contributions

By submitting a pull request, you agree that your contribution is licensed under the [MIT License](LICENSE) of this repository, and you confirm that you have the right to submit it ([Developer Certificate of Origin 1.1](https://developercertificate.org/)). Please do not submit content you copied from elsewhere unless its license allows this.
