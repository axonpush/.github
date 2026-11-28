<a href="https://axonpush.xyz"><img src="https://axonpush.xyz/brand/axonpush-og.png" alt="axonpush: know whether your AI agents finished the job" width="100%"></a>

# axonpush

**Know whether your AI agents finished the job.**

Your support agent tells a customer their £120 refund is on its way. Did
Stripe actually send it, once, for the right amount? axonpush checks every
claim an agent makes against the system that holds the result, and tells you
which requests really happened, which didn't, and which nobody can confirm yet.

## Where it matters

Agents now move money, care and careers. The same check works wherever an
agent's "done" has consequences:

- **Refunds:** the promised refund appears in Stripe, once, for the right amount.
- **Cancellations:** "you're cancelled" means billing stopped.
- **Prior authorisation:** the request reached the payer before its deadline.
- **Invoice payments:** each supplier invoice was paid exactly once.
- **Identity checks:** a customer marked verified has a passed check on file.
- **Hiring:** every stage from first call to paid placement is recorded.
- **Deploys:** "the fix is deployed" means deployed, and the errors stopped.

See all of them at [axonpush.xyz/use-cases](https://axonpush.xyz/use-cases).

## How it works

1. **Write a contract.** Describe what each request must produce and by when,
   in YAML, Zod or Effect Schema. It lives in your repository and is reviewed
   like any other code.
2. **Connect the source of truth.** Your own worker reads the real record back
   with your own credentials and publishes what it found. axonpush never holds
   provider credentials or makes changes for you.
3. **Read every case.** Each request ends with one of five results:

| Result | What it means |
| --- | --- |
| Confirmed | The record matches what was promised, on time |
| Not completed | The deadline passed and the record is missing or wrong |
| Could not be confirmed | The source could not be checked, so nobody can say |
| Pending | There is still time left |
| No result | Nothing has been evaluated yet |

Missing evidence is never counted as success.

```yaml
requirements:
  refund_in_stripe:
    trigger: { event: refund.promised }
    evidence:
      event: refund.recorded
      match:
        charge_id: trigger.charge_id
        amount: trigger.amount
        currency: trigger.currency
    source: stripe
    within: 10m
    max_matches: 1
    evidence_key: refund_id
```

The refund must appear in Stripe within ten minutes, for the same charge,
amount and currency. A second refund for the same request is flagged.

## When something needs a person

Risky changes, mismatches and records that can't be read go to one inbox.
An agent that offers £180 on a £120 order waits for a person. They approve,
edit or reject it, your worker issues the refund with your own key, and the
case is only verified once the refund is read back from Stripe and matches.

## When a case is missed, find out why

The evidence for investigating sits next to the case:

- **Live logs:** stream in over OpenTelemetry (`/v1/logs`) as they happen.
- **Traces:** come in over OpenTelemetry (`/v1/traces`).
- **Errors:** come from any Sentry SDK pointed at an axonpush DSN.
- **SQL:** query logs, spans and events with plain, read-only SQL, from the
  dashboard or from your coding agent.

## Set it up with your coding agent

axonpush has an MCP server, so Claude Code, Codex or Cursor can describe your
workflow, draft the contract, test it against fixtures and explain the change
before a person activates it.

```sh
claude mcp add axonpush https://api.axonpush.xyz/mcp --transport http --scope user
```

The [`skills`](https://github.com/axonpush/skills) repository adds
integration guides for common frameworks, including the Vercel AI SDK,
LangChain, LangGraph, Mastra, the OpenAI Agents SDK and Semantic Kernel.

## SDKs

| Package | Install |
| --- | --- |
| [`@axonpush/sdk`](https://www.npmjs.com/package/@axonpush/sdk) | `npm install @axonpush/sdk` |
| [`axonpush`](https://pypi.org/project/axonpush/) | `pip install axonpush` |
| [`AxonPush`](https://www.nuget.org/packages/AxonPush) | `dotnet add package AxonPush` |

All three live in [`sdks`](https://github.com/axonpush/sdks), are MIT licensed
and generate from one API contract. The Python and npm packages include the
`axonpush workflow` CLI for validating contracts, generating typed code and
testing fixtures offline.

## Links

[Website](https://axonpush.xyz) · [Documentation](https://docs.axonpush.xyz) · [Workflow quickstart](https://docs.axonpush.xyz/workflows-quickstart) · [Use cases](https://axonpush.xyz/use-cases) · [Create an account](https://app.axonpush.xyz/sign-up)
