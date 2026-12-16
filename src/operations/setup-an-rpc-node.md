---
title: Setup an Agave RPC Node
sidebar_label: Setup an Agave RPC Node
sidebar_position: 6
---

Since a Solana RPC server runs the same process as a consensus validator, first follow the instructions on
[how to setup a Solana validator](./setup-a-validator.md) to get started.
Note that you do not need to create a vote account if you are operating an RPC node.
An RPC node typically does not vote.

After your validator is running, you can refer to this section for the RPC node specific setup instructions.

_**WARNING:**_ The RPC service is _**NOT**_ intended to be directly exposed to the public internet. Operators who
intend to do so should be familiar with common strategies for protecting HTTP services from abuse. This topic
will not be covered in this document, nor will the team offer any guidance or technical support on the matter.

## Sample RPC Node

Below is an example `validator.sh` file for a `testnet` RPC server.

You will want to be aware of the following flags:

- `--full-rpc-api`: exposes the full set of RPC methods.
- `--enable-rpc-transaction-history`: stores and serves block and transaction
  history, including block times. Enabling this flag increases disk usage and
  I/O. Enable it separately from `--full-rpc-api`.
- `--no-voting`: runs the validator without participating in consensus. Typically, you do not want to run a validator as _both_ a consensus node and a full RPC node due to resource constraints.
- `--private-rpc`: does not publish the validator's open RPC port in the `solana gossip` command

> For more explanation on the flags used in the command, refer to the `agave-validator --help` command

```
#!/bin/bash
exec agave-validator \
    --identity /home/sol/validator-keypair.json \
    --known-validator 5D1fNXzvv5NjV1ysLjirC4WY92RNsVH18vjmcszZd8on \
    --known-validator dDzy5SR3AXdYWVqbDEkVFdvSPCtS9ihF5kJkHCtXoFs \
    --known-validator eoKpUABi59aT4rR9HGS3LcMecfut9x7zJyodWWP43YQ \
    --known-validator 7XSY3MrYnK8vq693Rju17bbPkCN3Z7KvvfvJx4kdrsSY \
    --known-validator Ft5fbkqNa76vnsjYNwjDZUXoTWpP7VYm3mtsaQckQADN \
    --known-validator 9QxCLckBiJc783jnMvXZubK4wH86Eqqvashtrwvcsgkv \
    --only-known-rpc \
    --full-rpc-api \
    --enable-rpc-transaction-history \
    --no-voting \
    --ledger /mnt/ledger \
    --accounts /mnt/accounts \
    --log /home/sol/solana-rpc.log \
    --rpc-port 8899 \
    --private-rpc \
    --dynamic-port-range 8000-8020 \
    --entrypoint entrypoint.testnet.solana.com:8001 \
    --entrypoint entrypoint2.testnet.solana.com:8001 \
    --entrypoint entrypoint3.testnet.solana.com:8001 \
    --expected-genesis-hash 4uhcVJyU9pJkvQyS88uRDiswHXSCkY3zQawwpjk2NsNY \
    --wal-recovery-mode skip_any_corrupted_record \
    --limit-ledger-size
```

### Solana Bigtable

The Solana blockchain is able to create many transactions per second. Because of the volume of transactions on the chain, it is not practical for an RPC node to store the entire blockchain on the machine. Instead, RPC operators use the `--limit-ledger-size` flag to specify how many blocks to store on the RPC node. If the user of the RPC node needs historical blockchain data, then the RPC server will have to access older blocks through a Solana bigtable instance.

If you are interested in setting up your own bigtable instance, see these docs in the Solana GitHub repository: [solana-labs/solana-bigtable](https://github.com/solana-labs/solana-bigtable)

### Example Known Validators

The identities of the [known validators](./guides/validator-start.md#known-validators) supplied in these example snippets (via the `--known-validator` flag) are:

- `5D1fNXzvv5NjV1ysLjirC4WY92RNsVH18vjmcszZd8on` - Anza
- `dDzy5SR3AXdYWVqbDEkVFdvSPCtS9ihF5kJkHCtXoFs` - MonkeDAO
- `Ft5fbkqNa76vnsjYNwjDZUXoTWpP7VYm3mtsaQckQADN` - Certus One
- `eoKpUABi59aT4rR9HGS3LcMecfut9x7zJyodWWP43YQ` - SerGo
- `9QxCLckBiJc783jnMvXZubK4wH86Eqqvashtrwvcsgkv` - Algo|Stake

## Examples for other clusters

Additional examples of other Solana cluster-specific validator commands can be found on the [Clusters](../clusters/available.md) page.

Keep in mind, you will still need to customize these commands to operate as an RPC node, as well as other
operator-specific configuration settings.

## Transaction history

The following calls require `--enable-rpc-transaction-history` even when
`--full-rpc-api` is enabled.

- `getBlock`, `getTransaction`, `getSignaturesForAddress`, and
  `getInflationReward`.
- `getSignatureStatuses` when the request includes
  `searchTransactionHistory: true`.

`getSignatureStatuses` still checks recent transaction statuses when
`searchTransactionHistory` is omitted or `false`.

In Agave 4.5, `getBlockTime(0)` returns the genesis timestamp even without
transaction history. `getBlockTime` can also return timestamps for recent
unfinalized slots that the node has finished processing and still holds in
memory. Starting with Agave 5.0, `getBlockTime` requires transaction history for
every slot, including slot 0.

Finalization can happen before the node finishes writing transaction history.
RPC results and block notifications may therefore lag behind finalization.
Clients should retry requests when history is temporarily unavailable.

### Optional transaction metadata

You don't need `--enable-extended-tx-metadata-storage` to vote or serve basic
transaction history.

If your RPC clients need `innerInstructions`, `logMessages`, or `returnData` in
`getTransaction` or `getBlock` responses, add
`--enable-extended-tx-metadata-storage` alongside
`--enable-rpc-transaction-history`. This tells the Transaction Status Service
(TSS) to save these fields for new transactions. It does not restore missing
fields in previously stored history.

If a Geyser plugin enables transaction notifications, TSS also saves these
fields when writing transaction history, even without the extended metadata flag.

### Shutdown and restart

For [planned restarts](./best-practices/general.md#restarting-your-validator),
run `agave-validator --ledger /mnt/ledger exit` and wait for shutdown to finish.
If your ledger is elsewhere, use the path you specified at startup.

Even with extended metadata storage disabled, TSS must finish writing pending
transaction records and removing discarded ones before the validator exits.
Shutdown may take longer when there is a backlog. Ensure that your service
manager or container does not forcibly terminate the validator during shutdown.

If the process crashes, is forcibly terminated, or TSS fails to drain, retained
history may be incomplete or contain transactions discarded during fast leader
handover. Restarting or loading a snapshot does not guarantee a repair. Do not
rely on affected history until it has been verified or rebuilt.

Search the shutdown logs for `TransactionStatusService is stopping because:`.
At the `ERROR` level, this message indicates that TSS failed to process a queued
operation. At the `INFO` level, it can appear during a normal shutdown. The
message `TransactionStatusService has stopped` alone does not confirm that all
pending writes and purges completed successfully.

## Account indexing

As the number of populated accounts on the cluster grows, account-data RPC
requests that scan the entire account set -- like
[`getProgramAccounts`](https://solana.com/docs/rpc/http/getprogramaccounts) and
[SPL-token-specific requests](https://solana.com/docs/rpc/http/gettokenaccountsbydelegate) --
may perform poorly. If your validator needs to support any of these requests,
you can use the `--account-index` parameter to activate one or more in-memory
account indexes that significantly improve RPC performance by indexing accounts
by the key field. Currently, it supports the following parameter values:

- `program-id`: each account indexed by its owning program; used by [getProgramAccounts](https://solana.com/docs/rpc/http/getprogramaccounts)
- `spl-token-mint`: each SPL token account indexed by its token Mint; used by [getTokenAccountsByDelegate](https://solana.com/docs/rpc/http/gettokenaccountsbydelegate), and [getTokenLargestAccounts](https://solana.com/docs/rpc/http/gettokenlargestaccounts)
- `spl-token-owner`: each SPL token account indexed by the token-owner address; used by [getTokenAccountsByOwner](https://solana.com/docs/rpc/http/gettokenaccountsbyowner), and [getProgramAccounts](https://solana.com/docs/rpc/http/getprogramaccounts) requests that include an spl-token-owner filter.
