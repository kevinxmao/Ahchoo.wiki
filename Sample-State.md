```
{
  entities: {
     users: {
        1: {
          id: 1,
          email: "ahchoo@invest.com ",
          firstName: "Dave",
          lastName: "Chappelle",
          funds: 12000
        },
        18: {
          id: 18,
          email: "ahchoo2@invest.com ",
          firstName: "John",
          lastName: "Doe",
          funds: 450
        }
      },
      holdings: {
        2: {
          id: 2,
          userId: 1,
          ticker: 'TSLA',
          quantity: 12,
          cost: 1200.34,
        },
        6: {
          id: 6,
          userId: 1,
          ticker: 'FTCH',
          quantity: 3,
          cost: 2187.87,
        },
      },
      companies: {
        1: {
          id: 1,
          ticker: 'TMUS',
          name: 'T-Mobile',
          price: 180.34,
          "52WeekHigh": 310.43,
          "52WeekLow": 149.22,
          "openPrice": 178.83,
          "high": 181.76,
          "low": 179,23,
          "prevClose": '180.23'
        }
      },
      watchlist: {
        3: {
          id: 3,
          userId: 1,
          title: 'buy',
          securities: [1, 2, 6, 98]
        },
      }
  },
  ui: {
    loading: true/false,
    modals: {},
    dropDowns: {}
  },
  errors: {
    login: ['Invalid credential'],
    signup: ['Email already registered', 'Password too short'],
    search: ['Not found'],
    trade: ['Not executable at this time']
  },
  session: {
    currentUserId: 1
  }
}
```