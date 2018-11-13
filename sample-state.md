# Sample State

```js
{
  entities: {
    stocks: {
      1: {
        id: 1,
        name: "bitcoin",
        symbol: "BTC",
        price: 6400,
        change: "+4%",
        details: "Bitcoin is the most well-known cryptocurrency",
        tagId: 12,
      },
      2: {
        id: 2,
        name: "Tesla",
        symbol: "TSLA",
        price: 342,
        change: "-2%",
        details: "Elon musk is the man",
        tagId: 14,
      },
    },
   tags: {
      12: {
        id: 12,
        name: "most traded"
      },
      14: {
        id: 14,
        name: "rising stars"
      },
    },
   watchlists: {
      5: {
        id: 5,
        user_id: 25,
        stock_ids: [1,2]
      },
    },
    users: {
      11: {
        id: 11,
        username: "mistertradey",
        email: "mrtrader@email.com"
      },
      25: {
        id: 25,
        username: "missustrader",
        email: "mrsmoney@email.com"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    watchlistbutton: ["Insufficient funds"],
  },
  session: { currentUserId: 25 }
}
```