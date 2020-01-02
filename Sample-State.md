```
{
  cryptocurrencies: {
    1: {
      id: 1,
      name: "bitcoin",
      symbol: "BTC",
      logo: "/cryptos/btc.png"
    },
    2: {
      id: 2,
      name: "ethereum",
      symbol: "ETH",
      logo: "/cryptos/eth.png"
    },
  },
  wallets: {
    1: {
       type: "BTC",
       amount: 3.45321023
     },
    2: {
       type: "ETH",
       amount: 30.45321023
    },
    3: {
       type: "USD",
       amount: 300.45321023
    },
  }
  ui: {loading: false},
  errors: {
    login: ["invalid credentials"],
    orderForm: ["insufficient funds"]
  },
  session: { currentUserId: 3}
}
```