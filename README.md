# XRPL Payment Channel Claim Checker

Check a cumulative payment-channel claim against amount and balance.

Checks an XRPL payment-channel claim offline: channel amount and balance in drops, distinct source/destination, 33-byte compressed public key, and a cumulative claim that must exceed the balance and not exceed the channel amount, reporting incremental and claimable drops plus expiration and cancel_after flags at a supplied Ripple-epoch time (a claim at or after cancel_after is rejected).

Single-file offline Python (standard library only), with a built-in `--self-test`. No network calls.

## Sample output

```
$ python3 xrpl_paychan.py channel.json --claim 650000 --now 800000000  # amount 1,000,000 drops, balance 400,000 drops
{
  "valid": true,
  "errors": [],
  "claimable_drops": 600000,
  "incremental_drops": 250000,
  "expired": false,
  "cancelable": false
}
```

## Limits

Offline arithmetic on supplied fields only; it does not verify the claim signature or query the XRP Ledger.

## Get it

- **Payhip:** https://payhip.com/b/LkClZ ($8)

This repository is documentation only — it contains no source code. The tool itself is the paid download at the Payhip link above.
