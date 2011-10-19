<pre>
  BIP: ???
  Title: Compact Signatures
  Author: Gavin Andresen <gavinandresen@gmail.com>
  Status: Draft
  Type: Standards Track
  Created: 18-10-2011
</pre>

==Abstract==

This BIP proposes new behavior for the OP_CHECKSIG, OP_CHECKSIGVERIFY, OP_CHECKMULTISIG, and OP_CHECKMULTISIGVERIFY opcodes when they are executed 'inside' an OP_EVAL.

==Motivation==

Optimize the size of transactions by using ECDSA key recovery and hashing.

==Specification==

The four signature-checking opcodes currently require 72-byte DER-encoded ECDSA signatures and a 65-byte ECDSA public keys. This proposal is to modify them to work with 65-byte "compact" ECDSA signatures and a 20-byte hash of the public key.

Existing form of a 1-of-2 OP_CHECKMULTISIG:
    {72-byte signature} 1 {65-byte public key} {65-byte public key} 2 OP_CHECKMULTISIG
Proposed:
    {65-byte compact signature} 1 {20-byte hash} {20-byte hash} 2 OP_CHECKMULTISIG

The format of the 65-byte ECDSA signature is:

    ...2-bits-in-a-byte and then two 32-byte coordinates of the point on the curve, right?

The 20-byte hash of the public key will be:

    RIPEMD160(SHA256(64-byte public key))

Signature checking will then consist of first recovering the full public keys from the compact signature (reference to ECDSA key recovery algorithm/paper/whatever?) and then verifying that the public key hashes to one of the provided hash values.

Unlike the full-public-key version of CHECKMULTISIG, the ordering of hashes with respect to the signatures shall be unimportant.

To simplify implementations, either the compact or the full form of both signatures and public keys must be used; using full signatures with public key hashes (or compact signatures and full public keys) must fail validation.

For backwards compatibility, the compact form is allowed only when the signature opcode is being evaluated as a result of an OP_EVAL opcode.

==Rationale==

Extracting full public keys from signatures and comparing them to a hash of the public key is secure and saves 45 bytes per public key. That is a significant savings, especially for large m-of-n transactions (a 1-of-10-signature-required transaction will be 450 bytes smaller using 10 20-byte hashes instead of 10 65-byte public keys).

One argument against this change is that it is a misplaced optimization; it would be better to optimize the wire protocol so that signatures were only requested when necessary for validation. For example, a client might request signature-less transactions from a peer and then only request and validate any transactions that were to or from public keys the client owned.

Another argument is that it would be cleaner to have new opcodes for this functionality (OP_CHECKHASH, OP_CHECKMULTIHASH) or that the transaction-sigining operation should be broken into discrete opcodes (perhaps OP_TXHASH, OP_PUBKEYRECOVER, OP_SIGCHECK)

==Backwards Compatibility==

If this change is included with OP_EVAL

==Reference Implementation==

https://github.com/gavinandresen/bitcoin-git/tree/op_eval

==SEE ALSO==

https://bitcointalk.org/index.php?topic=46538

"Bitcoin Address 01" BIP

OP_EVAL BIP

==Copyright==

This document has been placed in the public domain.
