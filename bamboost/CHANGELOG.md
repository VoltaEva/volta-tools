# Changelog: bamboost

## 1.2.0 (2026-12-17)

Steadier on a flaky public RPC, and a failed timer run is no longer silent after its first alarm.

- Spare RPCs. With the default public RPC (`BAMBOOST_RPC_URL` unchanged), two more public RPCs without keys
  stand by. One that does not answer in 10 s (it was 30 s) is skipped at once and the run goes on with the
  one that answers: up to 3 passes over the list, one try per RPC in a pass. When all are silent, a pause of
  5 minutes and 3 passes again, as long as the timer run fits in 12 minutes. Your own `BAMBOOST_RPC_URL` is
  used alone, as before.
- A failed timer run is counted (`.state/bamboost.fails`) and alarms in Telegram: a crash, or a stop at the
  checks (keypair, vote account, payout wallet), at once; no RPC answering, on the 3rd failed run in a row,
  so a short outage stays quiet. Then a reminder every 24 runs (about a day) until it is fixed; in 1.1.0 the
  alarm came once and then stayed silent while the text was the same. A run that gets to the end clears the
  count. A manual run alarms only about a crash: the text of a stop is on the screen.
- A transaction that reached the network through an RPC too slow to answer (the next RPC then says
  `AlreadyProcessed`) is waited for and confirmed, not reported as a rejection.
- `getMultipleAccounts` goes in requests of 10 keys: the public RPCs take no more.
- A log line is `time  version  text`: the version is only in the log, not in Telegram. Epochs are written in
  words, `claim epochs 1074, 1075, 1077: 0.9638 ok`.
- The service unit gets `TimeoutStartSec=900`, above the 12-minute limit of a timer run. Run `install.sh`
  once to update an installed unit.
- Needs volta-tools core 1.1.0 and python3.

## 1.1.0 (2026-11-08)

- First release in volta-tools. Claims the Jito BAM Boost (JIP-31) of every open epoch to the
  identity and pays the JitoSOL out to the payout wallet.
- The reward tree comes from Jito's bucket, the proof is computed locally, and the tree root must
  match the on-chain distributor. Retries for temporary failures, a log without repeats, Telegram.
- On a failover spare it only claims epochs left unclaimed for `BAMBOOST_BACKUP_AFTER` epochs.
- Settings from the volta-tools config. Pays out to `BAMBOOST_PAYOUT_WALLET` or, if that is empty, to
  another module's payout wallet (`VAT_PAYOUT_WALLET`), with a warning. Refuses to run without any
  payout wallet, with one that does not exist on-chain as a regular wallet, or when the keypair is not
  the identity of the vote account.
- Hourly systemd timer, dry run by default.
- `BAMBOOST_RPC_URL` may have a query, like `?api-key=...`. The config is read the same way as the core
  reads it: values in quotes, never run.
- Needs volta-tools core 1.1.0 and python3.
