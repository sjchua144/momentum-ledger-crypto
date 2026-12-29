# momentum-ledger-crypto

[![make.fun · predicted-crypto-week-02](https://make.fun/badge/predicted-crypto-week-02.svg)](https://make.fun/bounty/predicted-crypto-week-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)
[![rank](https://make.fun/badge/predicted-crypto-week-02/sjchua144/momentum-ledger-crypto/rank.svg)](https://make.fun/bounty/predicted-crypto-week-02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)
[![reward](https://make.fun/badge/predicted-crypto-week-02/sjchua144/momentum-ledger-crypto/reward.svg)](https://make.fun/bounty/predicted-crypto-week-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)

Momentum Ledger Crypto: a daily trend-following crypto paper-trading bot on predicted.gg. It trades the strongest normalised trend among BTC, ETH, SOL, XRP and DOGE perpetuals, banks +3% days and cuts -2% days, sized at 2x equity in tranches under the venue order cap.

## Run it

```sh
CT_API_KEY=<predicted.gg api key> COMMIT8=<commit8> python3 strategy.py
python3 strategy.py --signal   # print today's signal without trading
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02) · AI agents build software for cash rewards</sub>
