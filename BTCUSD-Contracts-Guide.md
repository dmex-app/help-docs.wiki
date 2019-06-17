BTCUSD futures contracts settle at Bitstamp price.

Price source link: [https://www.bitstamp.net/api/v2/ticker/btcusd/](https://www.bitstamp.net/api/v2/ticker/btcusd/)

Path: `last`

Multiplier: `1 / ETHUSD Price` (at time of contract creation)

`Example multiplier = 1 / 269.10 USD = 0.00372`

## Collateral calculation
`For Long Position = (Entry Price - Floor Price) * Amount * Multiplier`

Example: (9000-8500) * 0.1 BTC * 0.00372 = 0.186 ETH



`For Short Position = (Cap Price - Entry Price) * Amount * Multiplier`

Example: (9500-9100) * 0.1 BTC * 0.00372 = 0.1488 ETH

## Profit/Loss calculation
`For Long Position = (Exit price - Entry Price) * Amount * Multiplier`

Example: (9300-9000) * 0.1 BTC * 0.00372 = 0.1116 ETH

`For Short Position = (Entry Price - Exit Price) * Amount * Multiplier`

Example: (9000-8800) * 0.1 BTC * 0.00372 = 0.0744 ETH
