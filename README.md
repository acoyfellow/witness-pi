# witness

`witness` is a Pi extension. It checks a Pantry recipe before Pi sends a `pantry push` request to Pantry.

The default policy checks only `pantry` calls with `action: "push"`. It does not control other Pi tools or shell commands.

## Use It

Install the extension in Pi's global extension directory:

```sh
git clone https://github.com/acoyfellow/witness-pi \
  ~/.pi/agent/extensions/witness
```

Install dependencies and run the proof:

```sh
cd ~/.pi/agent/extensions/witness
bun install
bun run prove
```

The proof sends one unsafe recipe and one safe recipe through the real gate. It also verifies a receipt with Node `crypto`, changes the receipt, and verifies that the changed receipt fails.

Run the full checks with:

```sh
bun run check
```

## Default Gate

Pi sends each tool call through a `tool_call` event. `witness` registers a handler for that event.

For a `pantry push` call, the handler does these steps:

1. Read the recipe from the tool input.
2. Send the recipe to `recipe-safety`.
3. Allow the call when the checker returns a pass verdict.
4. Cancel the call when the checker returns a fail verdict.
5. Write a receipt for the verdict.

The default gate fails closed when it cannot read one recipe object with a string `code` field.

## Default Checker

`recipe-safety` is a deterministic syntax check. It has no network or file-system input.

It blocks a recipe when it finds one of these conditions:

- A known token pattern in the serialized recipe.
- A simple split secret prefix, such as `"sk-" + "..."`.
- A `machine.shell` capability without an executable shell binding.
- Direct `node:child_process` access without the `machine.exec` capability.
- Input interpolation in a command without both a traversal check and a character allowlist.

The checker is not a secret scanner or a sandbox. It does not detect every encoding or runtime fetch of a secret. Do not use it to prevent data exfiltration.

## Receipts

`witness` appends each pass or fail verdict to this file by default:

```txt
~/.pi/witness/receipts.jsonl
```

The extension tries to write a signed portable receipt with the schema `ref/e23-portable-receipt@1`. A receipt contains the tool name, checker name, result, detail, key ID, signature, and public key.

A person can verify the signature with the receipt, signature, and public key. A valid signature alone does not prove that you trust the signer. To enforce signer trust, pass an accepted public-key list to `verifyReceipt`.

If receipt signing fails, the extension writes the raw verdict record. Receipt logging is best effort. A logging failure does not stop the Pi session.

## Scope and Limits

`witness` is a gate for selected tool calls. It is not a Pi sandbox.

- The default policy watches only `pantry push`.
- A checker is trusted code that runs on your machine. Read a checker before you register it.
- A checker can block valid work. Review `~/.pi/witness/receipts.jsonl` and remove or adjust a checker that does not earn its cost.
- The default checker is a syntax screen. It does not stop a determined attacker.
- Keep the signing key outside the agent's readable environment when you need independent signing authority. See [`examples/fresh-account-e2e`](examples/fresh-account-e2e/).

## Project Files

- `src/extension.ts` registers the default rule and receipt writer.
- `src/gate.ts` evaluates tool calls and cancels failed calls.
- `verifiers/recipe-safety.ts` defines the default checker.
- `src/ref-receipt.ts` signs and verifies portable receipts.
- `docs/self-audit.md` describes receipt review.
- `examples/fresh-account-e2e/` contains the separate-account example and its recorded result.

## License

MIT
