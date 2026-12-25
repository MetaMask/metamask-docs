---
title: 'Dynamic SDK Integration - MetaMask Connect Solana'
sidebar_label: Dynamic SDK
description: Integrate MetaMask with Dynamic SDK for Solana dapps, combining wallet discovery UI with cross-platform MetaMask support and social sign-in.
toc_max_heading_level: 3
keywords:
  [
    connect,
    MetaMask,
    Dynamic,
    SDK,
    dapp,
    Wallet SDK,
    dynamic xyz,
    solana embedded wallet,
    social sign-in,
  ]
unlisted: true
---

:::info Legacy integration

The legacy MetaMask SDK (`@metamask/sdk`) provides an Ethereum provider.
The original Dynamic template uses Ethereum connectors and Wagmi.
For a direct MetaMask connection on Solana, use [MetaMask Connect Solana](../index.mdx).

The example below uses Dynamic's legacy v5 React SDK to discover and connect compatible
Solana wallets. Dynamic's MetaMask Solana connector uses MetaMask Connect Solana under the hood.
For new Dynamic integrations, see the [Dynamic JavaScript SDK migration guide](https://www.dynamic.xyz/docs/javascript/migrating-from-react/overview).

:::

# Connect to Solana using Dynamic SDK

Use Dynamic's wallet picker to connect a Solana wallet and submit a transfer.

## Prerequisites

- A [Next.js App Router project](https://nextjs.org/docs/app/getting-started/installation) with TypeScript.
- A [Dynamic environment ID](https://app.dynamic.xyz/) with Solana wallets enabled.
- A Solana wallet and a Dynamic environment configured for Solana devnet to try the transfer.

## Set up using a template

The [MetaMask SDK and Dynamic template](https://github.com/MetaMask/metamask-sdk-examples/tree/main/partners/dynamic)
demonstrates the legacy Ethereum integration. For Solana, use the manual setup below.

## Set up manually

### 1. Install dependencies

```bash npm2yarn
npm install @dynamic-labs/sdk-react-core@5.28.0 @dynamic-labs/solana@5.28.0 @solana/web3.js@1.98.1
```

Use the listed `@solana/web3.js` version to match the transaction types expected by the Dynamic signer.

### 2. Set up environment variables

In `.env.local`, set your Dynamic environment ID and a recipient's Solana devnet public address.

```text title=".env.local"
NEXT_PUBLIC_DYNAMIC_ENVIRONMENT_ID=<YOUR-ENVIRONMENT-ID>
NEXT_PUBLIC_SOLANA_RECIPIENT=<RECIPIENT-PUBLIC-ADDRESS>
```

### 3. Configure the React provider

Wrap the app content in `DynamicContextProvider` and register `SolanaWalletConnectors`.

```tsx title="app/providers.tsx"
'use client'

import { DynamicContextProvider } from '@dynamic-labs/sdk-react-core'
import { SolanaWalletConnectors } from '@dynamic-labs/solana'
import type { ReactNode } from 'react'

export function Providers({ children }: { children: ReactNode }) {
  const environmentId = process.env.NEXT_PUBLIC_DYNAMIC_ENVIRONMENT_ID

  if (!environmentId) {
    throw new Error('Set NEXT_PUBLIC_DYNAMIC_ENVIRONMENT_ID')
  }

  return (
    <DynamicContextProvider
      settings={{ environmentId, walletConnectors: [SolanaWalletConnectors] }}>
      {children}
    </DynamicContextProvider>
  )
}
```

Import `Providers` from `./providers` in `app/layout.tsx` and wrap `{children}` with it inside
the `<body>` element.

## Usage

Add the following page, then run `npm run dev`.
Select MetaMask or another compatible Solana wallet in the Dynamic widget.
The page uses `useDynamicContext` to read the primary wallet and
`isSolanaWallet` to check that it supports Solana.

The transfer uses the connected wallet's network and signer.
Select Solana devnet before testing. For MetaMask devnet testing, use the browser extension.
The signer returns a transaction signature after submission.

```tsx title="app/page.tsx"
'use client'

import { DynamicWidget, useDynamicContext } from '@dynamic-labs/sdk-react-core'
import { isSolanaWallet } from '@dynamic-labs/solana'
import {
  LAMPORTS_PER_SOL,
  PublicKey,
  SystemProgram,
  TransactionMessage,
  VersionedTransaction,
} from '@solana/web3.js'
import { useState } from 'react'

export default function Page() {
  const { primaryWallet } = useDynamicContext()
  const wallet = primaryWallet && isSolanaWallet(primaryWallet) ? primaryWallet : undefined
  const [status, setStatus] = useState('')
  const [sending, setSending] = useState(false)

  async function sendSol() {
    const recipient = process.env.NEXT_PUBLIC_SOLANA_RECIPIENT
    if (!wallet || sending) return
    if (!recipient) {
      setStatus('Set NEXT_PUBLIC_SOLANA_RECIPIENT')
      return
    }

    setSending(true)
    setStatus('')
    try {
      const from = new PublicKey(wallet.address)
      const to = new PublicKey(recipient)
      const connection = await wallet.getConnection()
      const { blockhash } = await connection.getLatestBlockhash('confirmed')
      const message = new TransactionMessage({
        payerKey: from,
        recentBlockhash: blockhash,
        instructions: [
          SystemProgram.transfer({
            fromPubkey: from,
            toPubkey: to,
            lamports: 0.01 * LAMPORTS_PER_SOL,
          }),
        ],
      }).compileToV0Message()

      const signer = await wallet.getSigner()
      const { signature } = await signer.signAndSendTransaction(new VersionedTransaction(message))
      setStatus(`Submitted: ${signature}`)
    } catch (error) {
      setStatus(error instanceof Error ? error.message : 'Transaction failed')
    } finally {
      setSending(false)
    }
  }

  return (
    <main>
      <DynamicWidget />
      <p>{wallet ? `Connected: ${wallet.address}` : 'Connect a Solana wallet'}</p>
      <button type="button" disabled={!wallet || sending} onClick={sendSol}>
        Send 0.01 SOL
      </button>
      <p role="status">{status}</p>
    </main>
  )
}
```

## Next steps

- [Send a legacy transaction](../guides/send-transactions/legacy.md) to transfer SOL using MetaMask Connect.
- [Sign messages](../guides/sign-data/sign-message.md) to verify wallet ownership or authorize offchain actions.
- [MetaMask Connect Solana methods](../reference/methods.md) for the full API reference.
