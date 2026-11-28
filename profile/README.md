<a href="https://axonpush.xyz"><img src="https://axonpush.xyz/brand/axonpush-og.png" alt="axonpush: know whether your AI agents finished the job" width="100%"></a>

# axonpush

**Know whether your AI agents finished the job.**

An agent says it booked the appointment, moved the candidate or sent the
message. axonpush checks that claim against the system that holds the result,
such as the calendar, the ATS or the CRM, and tells you which requests really
happened, which didn't, and which nobody can confirm yet.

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
  booking_record:
    trigger: { event: booking.accepted }
    within: 2m
    source: booking_adapter
    evidence:
      event: booking.record_observed
      match:
        person_ref: trigger.person_ref
        starts_at: trigger.starts_at
```

## When something needs a person

Risky changes, mismatches and records that can't be read go to one inbox.
A person approves, edits or rejects the change, your worker carries it out,
and the case is only verified once the record is read back and matches.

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

[Website](https://axonpush.xyz) · [Documentation](https://docs.axonpush.xyz) · [Booking quickstart](https://docs.axonpush.xyz/workflows-quickstart) · [Use cases](https://axonpush.xyz/use-cases) · [Create an account](https://app.axonpush.xyz/sign-up)
