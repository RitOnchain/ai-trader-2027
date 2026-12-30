[Library](../README.md) / [Crypto exchanges](README.md) / Crypto exchanges

# Crypto exchanges

Crypto exchanges you can reach from Python with one library called ccxt. 85 in total.

**How to use this**

- Run `pip install ccxt` once. Then `import ccxt` and use the call in the table, for example `ccxt.kraken().fetch_ticker('BTC/USD')`.
- Check that the exchange is legal where you live. If you create an API key, never allow withdrawals.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Exchange | Call |
|---|---|---|
| EX-001 | Alpaca | `ccxt.alpaca()` |
| EX-002 | ApeX | `ccxt.apex()` |
| EX-003 | Backpack | `ccxt.backpack()` |
| EX-004 | BeQuant | `ccxt.bequant()` |
| EX-005 | BigONE | `ccxt.bigone()` |
| EX-006 | Binance COIN-M Futures | `ccxt.binancecoinm()` |
| EX-007 | Binance US | `ccxt.binanceus()` |
| EX-008 | Binance USD-M Futures | `ccxt.binanceusdm()` |
| EX-009 | Bit2C | `ccxt.bit2c()` |
| EX-010 | Bit2me | `ccxt.bit2me()` |
| EX-011 | bitbank | `ccxt.bitbank()` |
| EX-012 | Bitbns | `ccxt.bitbns()` |
| EX-013 | Bitfinex | `ccxt.bitfinex()` |
| EX-014 | bitFlyer | `ccxt.bitflyer()` |
| EX-015 | Bithumb | `ccxt.bithumb()` |
| EX-016 | BitoPro | `ccxt.bitopro()` |
| EX-017 | Bitrue | `ccxt.bitrue()` |
| EX-018 | Bitso | `ccxt.bitso()` |
| EX-019 | Bitstamp | `ccxt.bitstamp()` |
| EX-020 | Bit.Team | `ccxt.bitteam()` |
| EX-021 | Bittrade | `ccxt.bittrade()` |
| EX-022 | Bitvavo | `ccxt.bitvavo()` |
| EX-023 | Blockchain.com | `ccxt.blockchaincom()` |
| EX-024 | Blofin | `ccxt.blofin()` |
| EX-025 | BTCBOX | `ccxt.btcbox()` |
| EX-026 | BTC Markets | `ccxt.btcmarkets()` |
| EX-027 | BtcTurk | `ccxt.btcturk()` |
| EX-028 | Btse | `ccxt.btse()` |
| EX-029 | Bullish | `ccxt.bullish()` |
| EX-030 | Bybiteu | `ccxt.bybiteu()` |
| EX-031 | Bybitid | `ccxt.bybitid()` |
| EX-032 | CEX.IO | `ccxt.cex()` |
| EX-033 | Coinbase Exchange | `ccxt.coinbaseexchange()` |
| EX-034 | Coinbase International | `ccxt.coinbaseinternational()` |
| EX-035 | Coincheck | `ccxt.coincheck()` |
| EX-036 | CoinMate | `ccxt.coinmate()` |
| EX-037 | Coinone | `ccxt.coinone()` |
| EX-038 | Coins.ph | `ccxt.coinsph()` |
| EX-039 | CoinSpot | `ccxt.coinspot()` |
| EX-040 | Crypto.com | `ccxt.cryptocom()` |
| EX-041 | Cryptomus | `ccxt.cryptomus()` |
| EX-042 | Deepcoin | `ccxt.deepcoin()` |
| EX-043 | Delta | `ccxt.delta()` |
| EX-044 | Deribit | `ccxt.deribit()` |
| EX-045 | dYdX | `ccxt.dydx()` |
| EX-046 | Extended | `ccxt.extended()` |
| EX-047 | Fmfwio | `ccxt.fmfwio()` |
| EX-048 | Foxbit | `ccxt.foxbit()` |
| EX-049 | Gateeu | `ccxt.gateeu()` |
| EX-050 | Gemini | `ccxt.gemini()` |
| EX-051 | Grvt | `ccxt.grvt()` |
| EX-052 | Hibachi | `ccxt.hibachi()` |
| EX-053 | HitBTC | `ccxt.hitbtc()` |
| EX-054 | Hollaex | `ccxt.hollaex()` |
| EX-055 | Independent Reserve | `ccxt.independentreserve()` |
| EX-056 | Indodax | `ccxt.indodax()` |
| EX-057 | Kalshi | `ccxt.kalshi()` |
| EX-058 | Kraken | `ccxt.kraken()` |
| EX-059 | Kraken Futures | `ccxt.krakenfutures()` |
| EX-060 | KuCoin Futures | `ccxt.kucoinfutures()` |
| EX-061 | LATOKEN | `ccxt.latoken()` |
| EX-062 | LBank | `ccxt.lbank()` |
| EX-063 | Lighter | `ccxt.lighter()` |
| EX-064 | Luno | `ccxt.luno()` |
| EX-065 | Mercado Bitcoin | `ccxt.mercado()` |
| EX-066 | ModeTrade | `ccxt.modetrade()` |
| EX-067 | Mudrex | `ccxt.mudrex()` |
| EX-068 | OKX Europe | `ccxt.myokx()` |
| EX-069 | Nado | `ccxt.nado()` |
| EX-070 | NDAX | `ccxt.ndax()` |
| EX-071 | OKX US | `ccxt.okxus()` |
| EX-072 | One Trading | `ccxt.onetrading()` |
| EX-073 | P2B | `ccxt.p2b()` |
| EX-074 | Pacifica | `ccxt.pacifica()` |
| EX-075 | Paradex | `ccxt.paradex()` |
| EX-076 | Paymium | `ccxt.paymium()` |
| EX-077 | Poloniex | `ccxt.poloniex()` |
| EX-078 | Polymarket | `ccxt.polymarket()` |
| EX-079 | Revolutx | `ccxt.revolutx()` |
| EX-080 | Tokocrypto | `ccxt.tokocrypto()` |
| EX-081 | Toobit | `ccxt.toobit()` |
| EX-082 | Upbit | `ccxt.upbit()` |
| EX-083 | WOOFi Pro | `ccxt.woofipro()` |
| EX-084 | Zaif | `ccxt.zaif()` |
| EX-085 | ZebPay | `ccxt.zebpay()` |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
