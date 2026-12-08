---
title: "Blind Signatures"
summary: "A blind signature lets someone sign a message without seeing what they signed. That one strange trick is the heart of anonymous credentials, privacy-preserving tokens, and the original dream of digital cash."
math: true
published: false
---

The phrase "blind signature" sounds like legal malpractice. Why would anyone sign something they cannot see?

In cryptography, the answer is privacy. A blind signature is a protocol where a user gets a signature from a signer, but the signer does not learn the message being signed. Later, anyone can verify the signature in the normal way. The signature is real. The signer participated. But the signer cannot connect the signing interaction to the final signed message when it appears later.

That tiny separation between **issuing** and **showing** is the whole point.

Think of a paper voting booth. Before you vote, an election worker checks that you are eligible and gives you an official ballot. They should know that you are allowed to vote, but they should not know which candidate you chose. Later, when your ballot is counted, the counter should know that the ballot is official, but not which voter it came from. Blind signatures are a digital version of this shape of interaction.

David Chaum introduced blind signatures in the context of untraceable payments. The dream was digital cash that behaves like physical cash: the bank can authorize a coin, the merchant can verify that the coin is valid, but the bank cannot reconstruct your entire shopping history from the coins you spend.

## The goal

There are three roles hiding inside the story:

- a **user**, who has a message $$m$$ they want signed
- a **signer**, who owns a signing key
- a **verifier**, who checks signatures under the signer's public key

In an ordinary signature scheme, the user sends $$m$$ to the signer, the signer returns $$\sigma = \text{Sign}(sk, m)$$, and later anyone can verify $$\text{Verify}(pk, m, \sigma) = 1$$.

In a blind signature scheme, the signer should still produce a valid signature, but should not learn $$m$$ during the signing interaction. The rough flow is:

1. The user blinds the message $$m$$ into a scrambled-looking value $$m'$$.
2. The signer signs $$m'$$.
3. The user unblinds the result into a normal signature $$\sigma$$ on $$m$$.
4. A verifier checks $$\sigma$$ exactly like an ordinary signature.

The magic trick is that the signer's operation on the blinded message can be transformed into a signature on the original message.

## A toy RSA version

Let's start with the clean textbook version, because it makes the algebra almost suspiciously nice.

Suppose the signer has an RSA public key $$(n, e)$$ and private key $$d$$, where

$$
ed \equiv 1 \pmod{\varphi(n)}.
$$

In textbook RSA signatures, a signature on message $$m$$ is

$$
\sigma = m^d \bmod n.
$$

Anyone can verify by checking

$$
\sigma^e \equiv m \pmod n.
$$

Now suppose the user does not want the signer to see $$m$$. The user samples a random blinding factor $$r$$ such that $$r$$ is invertible modulo $$n$$, and computes

$$
m' = m \cdot r^e \bmod n.
$$

The user sends $$m'$$ to the signer.

The signer signs the blinded message:

$$
s' = (m')^d \bmod n.
$$

Now expand that:

$$
s' = (m \cdot r^e)^d \equiv m^d \cdot r^{ed} \equiv m^d \cdot r \pmod n.
$$

So the signer has unknowingly returned the real signature multiplied by $$r$$. The user removes the blinding factor:

$$
\sigma = s' \cdot r^{-1} \bmod n.
$$

And now:

$$
\sigma \equiv m^d \pmod n.
$$

So $$\sigma$$ verifies as a valid RSA signature on $$m$$.

This is one of those protocols where the first reaction is "wait, that's allowed?" The signer only saw $$m \cdot r^e$$, which is randomized by $$r$$. But because RSA has this multiplicative structure, signing the blinded message gives the user exactly enough algebraic material to recover a signature on the original message.

## Why this gives privacy

The privacy property is usually called **blindness**.

Informally, blindness says that the signer cannot link a signing session to the unblinded signature that shows up later. If the signer participates in two signing sessions and later sees two valid signed messages, it should not be able to tell which session produced which final signature.

In the RSA sketch above, the random value $$r$$ acts like a mask. From the signer's perspective, the blinded message $$m' = m \cdot r^e$$ does not reveal the underlying $$m$$. Later, when the signer sees $$(m, \sigma)$$, the blinding factor is gone. The final signature looks like an ordinary RSA signature.

This is the part that makes blind signatures useful for privacy-preserving issuance:

- At issuance time, the signer can check that the user is allowed to receive one credential, token, coin, or ballot.
- At redemption time, a verifier can check that the object was legitimately issued.
- The issuer should not be able to link redemption back to the exact issuance session.

That is a very different privacy shape from simply encrypting a database. Encryption hides contents from outsiders. Blind signatures are about limiting what even the issuer can learn.

## But wait, can users mint infinite coins?

This is the first natural objection. If a signer cannot see what it signs, what stops a malicious user from getting one blind signature and turning it into many valid signatures?

This is where the other main security property comes in: **unforgeability**, often in a strengthened form called **one-more unforgeability**.

Roughly, if a user interacts with the signer $$q$$ times, they should not be able to walk away with $$q + 1$$ valid signatures. For digital cash, this is the difference between "the bank does not know which coin you spent" and "congratulations, everyone can print money."

Blind signature protocols therefore have two goals that pull in different directions:

- The signer should not learn what it signs.
- The user should not be able to obtain more signatures than the signer intended to issue.

Both matter. Blindness without unforgeability is a money printer. Unforgeability without blindness is just ordinary signatures with extra steps.

## Where blind signatures show up

The original motivating example is anonymous digital cash. A bank blindly signs a coin for you after debiting your account. Later, you spend the coin with a merchant. The merchant verifies the bank's signature and deposits the coin. The bank can tell that some valid coin came back, but should not be able to tell that it was yours.

The same pattern appears in other systems:

- **Anonymous credentials:** prove that some authority issued you a credential without revealing which issuance event was yours.
- **Privacy-preserving rate limits:** let a service issue a limited number of anonymous tokens to eligible users.
- **Privacy Pass-style tokens:** separate proving eligibility from later redeeming a token to access a service.
- **Electronic voting sketches:** authenticate that a voter is eligible without linking the eventual ballot to the voter.

The shared structure is always the same: authorize first, unlink later.

## The toy version is not the deployed version

The algebra above is useful for intuition, but textbook RSA signatures are not what you should deploy. Real RSA signatures need careful encoding and padding, and real blind-signature specifications include many details that the toy version ignores: message preparation, randomized or deterministic variants, side channels, key substitution attacks, and the exact verification format.

Modern RSA blind signatures are specified in RFC 9474 as RSABSSA, which is designed so the final unblinded signature can be verified as an RSA-PSS signature. That is a very practical design goal: after the blind issuance protocol is over, the result should look like a standard signature that ordinary verification libraries understand.

This is a recurring theme in cryptography. The beautiful version fits on a napkin. The deployable version has an RFC, test vectors, and a section called "Security Considerations" that you should actually read.

## The intuition I want to keep

Blind signatures are not about hiding the existence of an interaction. The signer still knows that it signed something for someone. They are about hiding the link between a signing interaction and the later signed object.

That link is exactly what many privacy problems are made of.

If I can prove I am eligible now, and later prove that I hold a valid token, but nobody can connect those two moments, then I get a small but powerful privacy primitive. Not a whole system by itself, but a very useful building block.

In one sentence:

> A blind signature lets an issuer say "yes, this is valid" without later being able to say "and I know exactly who used it."

## References

- David Chaum, "Blind Signatures for Untraceable Payments," CRYPTO 1982.
- RFC 9474, "RSA Blind Signatures."
- RFC 9576, "The Privacy Pass Architecture."
