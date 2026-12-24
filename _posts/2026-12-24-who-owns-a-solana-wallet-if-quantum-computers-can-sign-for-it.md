---
title: "Who owns a Solana wallet if quantum computers can sign for it?"
layout: post
description: "How could Solana protect existing wallets from quantum attacks? A look at Anza's experimental POKOS, how it works, and its current limitations."
last_modified_at: 2026-12-24
series: Crypto
---

Imagine you put some money in your Solana wallet, write down your seed phrase on a piece of paper and forget about it for 10 years.

Apparently, while you were gone, quantum computers became so powerful they could sign transactions on behalf of anyone, and you were supposed to move your money to a new wallet address that's quantum-proof like 3 years ago, either because the quantum computers that were built became so powerful they could forge Ed25519 signatures or because AI found a weakness in elliptic curve cryptography that makes it breakable on normal computers (which is probably what happened when Anthropic, OpenAI and the NSA sent out announcements for people to move to post-quantum cryptography).

But you missed the announcement.

I think it's kinda silly that the whole selling point of crypto is that you can write down a bunch of random words on a piece of paper and forget about it and, whenever you come back, still have access to your money (assuming you'd still have that paper in the first place).

Now AI and tech are moving so fast that apparently you also had to keep an eye on Twitter all the time.

Now, let's assume nobody has touched your money yet. You restore your wallet and sign a transaction asking the network to use your new post-quantum public key from now on.

At the same time, I, with access to hardware that can break any ECC signatures, sign another transaction asking it to use mine.

Both signatures are valid. How would a validator know which one of us is the actual owner?

## What do you have that I don't?

You still have the piece of paper.

And the interesting thing about Ed25519 is that the secret I would need to sign transactions on your behalf and the secret your wallet started with are two different things.

Here's a simplified version of how [Ed25519 generates a public key](https://www.rfc-editor.org/rfc/rfc8032.html#section-5.1.5):

```mermaid
flowchart TD
    seed["32-byte signing seed"] --> hash["SHA-512"]
    hash --> first["first 32 bytes"]
    hash --> last["last 32 bytes"]
    first --> bits["set/clear a few bits"]
    last --> signing["used in signing"]
    bits --> scalar["secret scalar"]
    scalar --> multiply["multiply by base point"]
    multiply --> key["public key"]
```

The 32-byte seed here is what you give Ed25519 to generate a key pair. Getting from the words on your piece of paper to those 32 bytes is a separate process (and depends on your wallet).

For a regular Solana key pair, the public key is also the address. So even if you only received money and never signed a single transaction, whoever sent you the money already knows your public key.

A sufficiently powerful quantum computer running Shor's algorithm could recover the secret scalar from that public key. That's enough for me to sign transactions. But it doesn't give me the original input to SHA-512, which is that master seed phrase on your piece of paper.

So you know something I don't.

Now all you have to do is convince a bunch of strangers on the Solana network that you know it without telling them what it is. Because you can't tell them what it is: it's your master seed, and all your keys are derived from it.

## Proof of Knowledge of Seed

This is the idea behind [POKOS](https://github.com/anza-xyz/cryptography/tree/b7d41a26a4d4b0a68767c71f81ec52668303bb48/experimental/ed25519-pokos). It's an experiment by Anza, one of the teams working on Solana.

The [paper Anza references](https://eprint.iacr.org/2025/1368) suggests using a zero-knowledge proof to authorize a new post-quantum signing key for an existing address. In plain English, what you'd want to tell the network is:

> I know the seed that produced this address, and this is the new public key I want to use for it.

You'd use the proof to switch keys. After that, you'd use the new key to sign transactions. POKOS itself is **not** a post-quantum signature scheme. It's a zero-knowledge proof that proves you still have that piece of paper with your seed phrase on it.

But why bother keeping the same address? Can't you just move the money?

Imagine I wrote a Solana program that locks up some money for 5 years and only allows your address to withdraw it afterward. I also gave up the authority to upgrade the program (so you wouldn't have to trust me).

Good luck asking me to change your address, because I can't.

If the network can change how it authenticates you while the program still sees the same signer, neither of us has to do anything about the program.

There's a catch: the network also has to stop accepting ordinary Ed25519 signatures for withdrawals **before** somebody uses one to empty the account. And having a way to prove the money was yours isn't going to bring it back.

## What does Anza's code actually prove?

The number that caught my eye in [Anza's README](https://github.com/anza-xyz/cryptography/blob/b7d41a26a4d4b0a68767c71f81ec52668303bb48/experimental/ed25519-pokos/readme.md) was 55 milliseconds.

That's how long it took them to generate a proof in their example. Verifying it took 13 milliseconds, and the whole thing (proof, signature, public key and a bit of bookkeeping) took up 400,848 bytes.

So what did they manage to prove in 55 milliseconds?

Here's pretty much the whole computation inside the proof:

```text
commit_of_seed = SHA512("commit"    || seed)
sk_seed        = SHA512("derive-sk" || seed)[0..32]
hash_of_sk     = SHA512("hash-sk"   || sk_seed)
```

The labels are padded to 32 bytes each. Add 32 bytes of input and each of the three messages fits in a single SHA-512 block, including padding.

Anza uses [Plonky3](https://github.com/Plonky3/Plonky3) to generate a STARK proof for those three hash computations. The two values it makes public are `commit_of_seed` and `hash_of_sk`.

Scroll up to the diagram and see if you can find the part where we get the Solana address. It's missing.

According to Anza, their attempt at proving the whole thing took **over a billion gates**, mostly because of the cost of doing the elliptic curve arithmetic inside the proof.

So in this experiment they left that part out and used a regular Ed25519 signature over the two hashes instead.

And this is where the distinction between signing something and proving where your signing key came from matters.

I can sign a picture with my SSH key. You can verify the signature and be reasonably sure that whoever controls my SSH key signed the picture.

But you still would have no idea how I generated my SSH key.

The [verifier](https://github.com/anza-xyz/cryptography/blob/b7d41a26a4d4b0a68767c71f81ec52668303bb48/experimental/ed25519-pokos/src/verifier.rs) checks the proof and the signature separately. The question we started with, "Does the seed in this proof produce this particular Solana address?" is still unanswered.

Also, the prototype adds its own `derive-sk` step. If you already have the 32 bytes your wallet gave Ed25519 and pass them to this prototype as `seed`, it'll derive a different signing seed and you'll generally end up with a different address.

Also, I think I should say this: don't try this with your actual wallet seed. The code is experimental, and you shouldn't assume the proof keeps the seed private. This is JUST a source review, not a cryptographic audit. And I don't know shit about cryptography. I'm not a cryptographer (although I work a lot with cryptography in my day-to-day work).

## But what about those in a cave?

Imagine you want to go to a cave for a decade and never come back. Never check your Solana wallet. Never refresh your Twitter feed every 5 seconds. Never wake up and check CoinMarketCap.

**Do you have to do anything before you go into the cave?**

If you had to register a backup key or publish a commitment to your master seed beforehand, that might work just fine for a wallet you create today. It doesn't do much for one you created in 2021 and haven't touched since.

That's what I find interesting about proving knowledge of a seed. The public key is already there. Your wallet did the work of generating it years ago, without knowing anything about a future migration that might happen.

Whether Solana will use POKOS for this is still something that we don't know for sure. The [experimental crate](https://github.com/anza-xyz/cryptography/tree/b7d41a26a4d4b0a68767c71f81ec52668303bb48/experimental/ed25519-pokos) doesn't even take a replacement public key as input yet.

But still, it's a very clever approach to this kind of problem and way better than the approach of Bitcoin's team, which is debating whether they should freeze Satoshi's coins or not.
