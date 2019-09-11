```js
{
  entities: {
    users: {
      13: {
        id: 13,
        username: "kevin"
      },
        33: {
          id: 33,
          username: "mohit"
        },
      688: {
        id: 688,
        username: "mary"
      }
    },
    followingList: {
      95: { 
        id: 95
        userId: 13
        productListingId: 987
      },
      131: {
        id: 131
        userId: 13
        productListingId: 149
      },
      273: {
        id: 273
        userId: 688  
        productListingId: 639
        },
      952: {
        id: 952
        userId: 688  
        productListingId: 149
      },
      616: {
        id: 616
        userId: 33
        productListingId: 987
      }
    },
    products: {
      222: {
        id: 222
        title: "Supreme Steiff Bear"
        description: "One of the most sought after items of the Fall/Winter 2018 season. Teddy Bear."
        brand: "Supreme"
        release_date: 'FW18'
        retail_price: 105.00
      },
      444: {
        id: 444
        title: "Jordan 1 Retro High UNC"
        description: "New colorway on the classic Jordan 1's. Features Obsidian and University Blue colors"
        brand: "Jordan Brand"
        release_date: '08/20/19'
        retail_price: 160.00

      },
      555: {
        id: 555
        title: "BAPE 1st Camo By Bathing Tee"
        description: "Classic Bathing Ape camo colored logo tee"
        brand: "A Bathing Ape"
        release_date: '09/09/2018
        retail_price: 78.00
      }
    },
    productListings: {
      149: {
        id: 149
        productId:222
        sellerId: 33
        size: "N/A"
        condition: 'New'
        currentPrice: 202.00
      },
      639: {
        id: 639
        productId:444
        sellerId: 13
        size: "9"
        condition: 'Good'
        currentPrice: 375.00
      },
      987: { 
        id: 987
        productId: 555
        sellerId: 688
        size: "L"
        condition: 'Used'
        currentPrice: 105.00
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signupForm: ["Invalid username and/or password"],
  },
  session: { currentUserId: 13 }
}
```