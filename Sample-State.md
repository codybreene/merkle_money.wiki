```js
{entities: {
  cryptocurrencies: {
    1: {
      id: 1,
      name: "bitcoin",
      symbol: "BTC",
      price: 7322.99,
      logo: "/cryptos/btc.png",
      chart: "/somesite/api/btc"
    },
    2: {
      id: 2,
      name: "ethereum",
      symbol: "ETH",
      price: 102.88
      logo: "/cryptos/eth.png",
      chart: "/somesite/api/eth"
    },
  },
  wallets: {
    1: {
       id: 1,
       currency: "BTC",
       amount: 3.45321023
     },
    2: {
       id: 2,
       currency: "ETH",
       amount: 30.45321023
    },
    3: {
       id: 3,
       currency: "USD",
       amount: 300.45321023
    },
  },
  recentActivity: {
    1: {
       id: 1,
       date: "2019-09-01",
       txnType: "buy",
       details: "Mastercard xxxxxx3945",
       currency: "BTC",
       amount: 3.45321023
     },
    2: {
       id: 2,
       date: "2019-09-19",
       txnType: "buy",
       details: "Mastercard xxxxxx3945",
       type: "ETH",
       amount: 30.45321023
    },
    3: {
       id: 3,
       date: "2019-10-01",
       txnType: "sell",
       details: "Mastercard xxxxxx3945",
       type: "LTC",
       amount: 300.45321023
    },
   },
  },
  ui: {loading: false},
  errors: {
    login: ["invalid credentials"],
    orderForm: ["insufficient funds"]
  },
  session: { currentUserId: 3}
}
```