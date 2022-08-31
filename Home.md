## Here it is only one change method: **nft_buy_pack**
```rust
pub fn nft_buy_pack(&mut self, receiver_id: AccountId) -> Token;
```

### How to call with near-cli:

```bash
near call <contract_name> nft_buy_pack '{"receiver_id": "<pack_receiver_account_id>"' --accountId <your_account_id> --deposit <deposit>
```

Deposits avalable (in NEAR):
- USUAL – 1N
- RARE – 2N
- SUPER_RARE – 3N
- MYTH – 4N
- EXCLUSIVE – 5N