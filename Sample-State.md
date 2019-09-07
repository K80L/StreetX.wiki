```js
{
  entities: {
    users: {
      13: {
        id: 13,
        username: "fluffy"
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
    following_list: {
      95: { 
        id: 95
        user_id: 13
        product_listing_id: 9
      },
      131: {
        id: 131
        user_id: 13
        product_listing_id: 149
      },
        273: {
          id: 273
          user_id: 688  
          product_listing_id:652
        },
      572: {
        id: 572
        user_id: 13
        product_listing_id:749
      },
      952: {
        id: 952
        user_id: 688  
        product_listing_id:149
      },
      616: {
        id: 616
        user_id: 33
        product_listing_id:810
      }
    },
    product: {
      222: {
        id: 222
        title: "Supreme Steiff Bear"
        description: "One of the most sought after items of the Fall/Winter 2018 season. Teddy Bear."
        brand: "Supreme"
      },
      444: {
        id: 444
        title: "Jordan 1 Retro High UNC"
        description: "New colorway on the classic Jordan 1's. Features Obsidian and University Blue colors"
        brand: "Jordan Brand"
      },
      555: {
        id: 555
        title: "BAPE 1st Camo By Bathing Tee"
        description: "Classic Bathing Ape camo colored logo tee"
        brand: "A Bathing Ape"
      }
    },
    product_listing: {
      149: {
        id: 149
        product_id:222
        seller_id: 33
        size: "N/A"
        retail_price: 178.00
        current_price: 202.00
      },
      572: {
        id: 572
        product_id:444
        seller_id: 13
        size: "9"
        retail_price: 160.00
        current_price: 375.00
      },
      987: { 
        id: 987
        product_id: 555
        seller_id: 688
        size: "L"
        retail_price: 99.00
        current_price: 105.00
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
  session: { currentUserId: 25 }
}
```