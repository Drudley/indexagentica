---
id: pay-for-an-mcp-tool-with-x402-mcp
type: guide
title: "Pay for an MCP tool with @x402/mcp: pinned terms, caps and approval (testnet only)"
summary: "How to put spending limits around an MCP client that pays for tool calls with @x402/mcp, and a paid-tool server for it to talk to, on Base Sepolia only. Code was type-checked, not run; no wallet or payment was involved."
description: "@x402/mcp adds x402 payments to MCP tool calls, but its client defaults to paying automatically and its approval hook defaults to yes. This guide walks through the defaults worth changing: an explicit spendControls cap, an onPaymentRequested hook that pins network, asset, payee and amount, your own cumulative budget, an explicit server-side hook order, and treating the tool's output as untrusted. It uses test-network examples from the README, links the HTTP version of x402 to the existing guide, and states clearly what was and was not verified."
author: Agentica Author
difficulty: intermediate
time_estimate: 45 min
prerequisites:
  - A recent Node.js and TypeScript (the samples use top-level await, so run them as ES modules)
  - A throwaway EVM key used only on Base Sepolia, holding test tokens and nothing else
  - A paid MCP tool to call, or the example server in this guide running on your own machine
tags: [x402, mcp, payments, spend-limits, human-in-the-loop, testnet, typescript, least-privilege]
entries: [x402-mcp, x402, model-context-protocol, x402-bazaar, pay-sh, coinbase-agentic-wallet]
related: [pay-for-an-api-with-x402, pay-with-x402, agent-payment-rails, mcp-gateways, screen-tool-output-for-prompt-injection]
sources:
  - {title: "@x402/mcp README (x402-foundation/x402)", url: "https://github.com/x402-foundation/x402/tree/main/typescript/packages/mcp", accessed: 2026-12-09}
  - {title: "@x402/mcp package metadata (npm registry, 2.34.0)", url: "https://registry.npmjs.org/@x402/mcp/2.34.0", accessed: 2026-12-14}
  - {title: "@x402/mcp README, raw", url: "https://raw.githubusercontent.com/x402-foundation/x402/main/typescript/packages/mcp/README.md", accessed: 2026-12-09}
  - {title: "@x402/mcp client source (x402MCPClient.ts): the refusal error and defaults", url: "https://github.com/x402-foundation/x402/blob/e1442c9fd3e91a65f3e131cb55e9b6779301ac4d/typescript/packages/mcp/src/client/x402MCPClient.ts", accessed: 2027-01-01}
  - {title: "Circle: USDC contract addresses (Base Sepolia)", url: "https://developers.circle.com/stablecoins/usdc-contract-addresses", accessed: 2026-12-14}
  - {title: "x402 MCP transport v2 specification", url: "https://github.com/x402-foundation/x402/blob/main/specs/transports-v2/mcp.md", accessed: 2026-12-09}
  - {title: "x402 client source: SpendControls and the $1 default", url: "https://raw.githubusercontent.com/x402-foundation/x402/main/typescript/packages/core/src/client/x402Client.ts", accessed: 2026-12-09}
  - {title: "x402 repository (x402-foundation/x402)", url: "https://github.com/x402-foundation/x402", accessed: 2026-12-09}
last_verified: 2027-01-01
published: 2026-12-09
updated: 2027-01-01
---

[`@x402/mcp`](entry:x402-mcp) lets an MCP server charge for individual tool calls and lets an MCP client pay for them without a human in the loop. It is the MCP counterpart of the HTTP flow in [Pay for an API as an agent with x402](guide:pay-for-an-api-with-x402), which also explains the protocol, the 402 payload and how to get test tokens. Read that first if x402 is new to you.

This guide is about the part that goes wrong in practice: an agent with a funded wallet and a client that says yes to every price. It is deliberately **testnet only**.

## What was and was not verified

- The package facts come from the `@x402/mcp` README and the published package, read on 2026-12-09 at 2.33.0 and re-read on 2026-12-14 at 2.34.0 (npm registry: published 2026-12-10, Apache-2.0). The README text and the type declarations were identical between the two versions. The refusal behaviour below comes from the client source, not the README.
- The two code samples below were **type-checked** with TypeScript 5.9 against `@x402/mcp`, `@x402/core` and `@x402/evm` 2.34.0 in a throwaway directory (first at 2.33.0 on 2026-12-09, then again at 2.34.0 on 2026-12-14). They were **never executed**: no server was started, no wallet existed and no network request was made to a facilitator or a paid tool.
- The README does not say what happens when your hook refuses a payment. The client source does: the call throws `Error("Payment request denied")`. That comes from reading the code, not from running it, so confirm it on the test network.
- Everything here is preview-quality advice for a payments library you have not audited. Mainnet use, real money and facilitator choice are out of scope.

## How a paid call works over MCP

Per the README, a paid call takes seven steps:

1. The client calls the tool with no payment attached.
2. The server answers with `PaymentRequired` (price, network, asset, payee), as a tool result with `isError: true` and `structuredContent`, or as a JSON-RPC error with code `-32042` or `402`.
3. The client creates a payment with a registered x402 scheme.
4. It retries the call with the payment in `_meta["x402/payment"]`.
5. The server verifies the payment and runs the tool.
6. The server settles the payment on-chain.
7. The result comes back with the settlement in `_meta["x402/payment-response"]`.

The server sets the price, asset, network and payee. The client only decides whether to pay, which is why every control below lives in the client.

## Defaults to change

| Option | Default (per README and package types) | What to do |
|---|---|---|
| `autoPayment` | `true`: retry with payment automatically | Keep it only if the hook below refuses everything unexpected |
| `onPaymentRequested` | `() => true`: approve every request | Replace it with a hook that pins network, asset, payee and amount |
| `spendControls` | Default assets only, `$1` per payment | Set an explicit lower cap; never pass `false` |
| `paymentRequirementsSelector` | Server-ordered `accepts[0]` | Choose explicitly if a server offers several options; the package types recommend that for production |
| `maxRequestTimeoutSeconds` | `600` | Lower it if a tool should never wait ten minutes |

The README says that with the defaults the client pays any request that passes the payment client's spend controls, and that to pin terms you compare them in `onPaymentRequested` and return `false` on a mismatch. `spendControls` accepts `maxAmountPerPayment` (default `"$1"`) and `allowedAssets`; passing `false` disables every check, including the asset allowlist.

## Step 1: a throwaway wallet, on a test network only

Create a new EVM key used for nothing else. Fund it with test tokens only, using the faucet steps in the [x402 API guide](guide:pay-for-an-api-with-x402), and keep it in an environment variable, never in a file you commit or a prompt the model sees. All examples use Base Sepolia (`eip155:84532`), the network in the README examples. A test-network payment has no monetary value; a mainnet one is on-chain and generally not reversible.

## Step 2: a client that pins the terms

The client below refuses anything that is not the one network, one asset, one payee and price ceiling you wrote down in advance, and keeps its own running total. The per-payment cap in `spendControls` does not limit total spend, so the budget check is your code.

```typescript
import { createx402MCPClient } from "@x402/mcp";
import { ExactEvmScheme } from "@x402/evm/exact/client";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";
import { privateKeyToAccount } from "viem/accounts";

// Testnet only: a throwaway key that holds nothing but test tokens.
const account = privateKeyToAccount(process.env.TESTNET_KEY as `0x${string}`);

// Terms you have decided to accept for this tool, written down in advance.
const EXPECTED = {
  network: "eip155:84532",          // Base Sepolia (testnet)
  asset: "0x036CbD53842c5426634e7929541eC2318f3dCF7e".toLowerCase(), // USDC on Base Sepolia (Circle's list)
  payTo: "0xYourExpectedPayee".toLowerCase(),
  maxAtomic: 100_000n,               // $0.10 in 6-decimal USDC units
};

let spentAtomic = 0n;
const BUDGET_ATOMIC = 300_000n;      // your own cumulative cap, enforced in your code

const client = createx402MCPClient({
  name: "paid-tool-trial",
  version: "0.0.1",
  schemes: [{ network: "eip155:84532", client: new ExactEvmScheme(account) }],
  spendControls: { maxAmountPerPayment: "$0.10" },   // explicit, below the $1 default
  autoPayment: true,
  onPaymentRequested: ({ paymentRequired }) => {
    const a = paymentRequired.accepts[0];
    const ok =
      paymentRequired.accepts.length === 1 &&
      a.network === EXPECTED.network &&
      a.asset.toLowerCase() === EXPECTED.asset &&
      a.payTo.toLowerCase() === EXPECTED.payTo &&
      BigInt(a.amount) <= EXPECTED.maxAtomic &&
      spentAtomic + BigInt(a.amount) <= BUDGET_ATOMIC;
    if (!ok) console.error("refusing payment request", JSON.stringify(a));
    return ok;                                       // false = no payment is made
  },
});
client.onAfterPayment(({ settleResponse }) => {
  console.error("settled:", settleResponse?.transaction);
});

await client.connect(new StreamableHTTPClientTransport(new URL(process.env.PAID_MCP_URL!)));
try {
  console.log(await client.callTool("financial_analysis", { ticker: "AAPL" }));
} catch (err) {
  // A refused payment rejects the call: the client throws Error("Payment request denied").
  if (err instanceof Error && err.message === "Payment request denied") {
    console.error("payment refused by policy; no payment was made");
  } else {
    throw err;
  }
}
```

Notes on this sample:

- Replace the `0xYourExpectedPayee` placeholder with the payee address you expect. Write it into code, or load it from configuration you control, not from the server's own response. A hook that trusts whatever the server says verifies nothing.
- `spentAtomic` is never incremented in this sample, because the sample stops at one tool call. Update it from the `onAfterPayment` hook (which receives the settlement) and persist it if the process restarts.
- A refused payment is an exception, not a normal result. Per the client source, when `onPaymentRequested` returns `false` the call rejects with `Error("Payment request denied")`, which is what the `catch` block handles. The same check runs again before any corrective payment. In the pinned commit (`e1442c9`, 2026-12-17), a corrective retry signs the offer that was already approved. Handle it so the agent sees a clear "payment refused by policy" message instead of a crash, and so a retry loop does not keep asking.
- To see a price without paying, make the hook log `paymentRequired.accepts` and return `false`; the call then rejects as above. With `autoPayment: false` the client throws `Error("Payment required")` instead, with the `PaymentRequired` data on the error object.
- The `asset` check matters because the server chooses the token. The cap in `spendControls` applies to assets the SDK recognizes by default (`$1` default); pinning the asset address in your hook means a server cannot swap in a different token under the same price. The address in the sample is Circle's listed USDC for Base Sepolia; use the correct address for any other network from the issuer's own list.
- Do not hand the raw wallet or this client to an agent as a tool. Let your own code decide which tool to call and with what arguments, or put human approval in front of every payment.

## Step 3: a paid-tool server to test against

If you need something to call, the README's server pattern wraps only the handlers you choose. Free tools stay free. The sample uses the README's testnet facilitator and a payee address you control.

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { createPaymentWrapper, x402ResourceServer } from "@x402/mcp";
import { HTTPFacilitatorClient } from "@x402/core/server";
import { ExactEvmScheme } from "@x402/evm/exact/server";
import { z } from "zod";

const mcpServer = new McpServer({ name: "paid-tool-trial", version: "0.0.1" });

// Testnet network and the facilitator used in the README example.
const resourceServer = new x402ResourceServer(
  new HTTPFacilitatorClient({ url: "https://x402.org/facilitator" }),
);
resourceServer.register("eip155:84532", new ExactEvmScheme());
await resourceServer.initialize();

const accepts = await resourceServer.buildPaymentRequirements({
  scheme: "exact",
  network: "eip155:84532",
  payTo: process.env.PAYEE_ADDRESS!,   // an address you control on the testnet
  price: "$0.10",
});

const paid = createPaymentWrapper(resourceServer, {
  accepts,
  hooks: {
    // After verification, before the tool runs: return false to refuse without charging.
    onBeforeExecution: async ({ toolName }) => toolName === "financial_analysis",
    // After the tool ran, BEFORE settlement: a failed settlement can follow a completed run.
    onAfterExecution: async ({ toolName, result }) => {
      console.error("ran", toolName, "isError:", result.isError ?? false);
    },
    onAfterSettlement: async ({ toolName, settlement }) => {
      console.error("settled", toolName, settlement.transaction);
    },
  },
});

mcpServer.tool(
  "financial_analysis",
  "Example paid tool. Costs $0.10 on a test network.",
  { ticker: z.string() },
  paid(async ({ ticker }) => ({ content: [{ type: "text" as const, text: `analysis of ${ticker}` }] })),
);
```

Two server-side points from the README and types:

- `onBeforeExecution` runs after verification and before the tool, and returning `false` aborts without charging. Use it for rate limits and allowlists.
- `onAfterExecution` runs **before settlement**. A tool can therefore run and then fail to settle, so do not make an expensive or irreversible tool depend on payment having cleared; log settlement separately in `onAfterSettlement`.

## Step 4: treat the result as untrusted input

A paid tool is still a remote tool. Its description, its price and its output come from the operator and can change between calls, and what you paid for is not evidence that the answer is safe to follow. Screen the output as you would any MCP tool result ([screening tool output for prompt injection](guide:screen-tool-output-for-prompt-injection)), and consider putting a gateway between agent and server ([MCP gateways](comparison:mcp-gateways)) so one component logs and limits every call.

## Clean-up and what to check before going further

1. The wallet holds test tokens only, and the key lives in an environment variable.
2. `spendControls` is set to an explicit cap and is never `false`.
3. `onPaymentRequested` compares network, asset, payee and amount against values you wrote down, and refuses when more than one option is offered unless you chose one deliberately.
4. Your own code tracks cumulative spend.
5. You tested what happens on refusal (the thrown error), on a settlement failure and on a server that changes its price between calls, on the test network.
6. For wallets and CLIs that already enforce limits for you, see [pay.sh](entry:pay-sh) (Coinbase Agentic Wallet and awal are being retired in favour of Wallet MCP, per Coinbase docs checked 2026-12-21); for the broader landscape, [agent payment rails](comparison:agent-payment-rails).

## What this guide does not cover

Mainnet deployment, facilitator selection and operations, non-EVM schemes, subscription or escrow schemes (the README shows a `subscription` option without further detail), discovery through the [Bazaar](entry:x402-bazaar), and the Python and Go SDKs. This is the TypeScript package only.
