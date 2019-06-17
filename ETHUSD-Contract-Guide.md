ETHUSD futures contracts settle at Bitstamp price.

Price source link: [https://www.bitstamp.net/api/v2/ticker/ethusd/](https://www.bitstamp.net/api/v2/ticker/ethusd/)

Path: `last`

## Collateral calculation
`For Long Position = (Entry Price - Floor Price) * Amount / Floor Price`

Example: (270-200)  * 1 ETH / 200 = 0.35 ETH



`For Short Position = (Cap Price - Entry Price) * Amount / Cap Price`

Example: (300-270) * 1ETH / 300 = 0.1 ETH

## Profit/Loss calculation
`For Long Position = (Exit price - Entry Price) * Amount / Exit Price`

Example: (270-250) * 1 ETH / 270 = 0.074 ETH

`For Short Position = (Entry Price - Exit Price) * Amount / Exit Price`

Example: (250-220) * 1 ETH / 220 = 0.137 ETH
