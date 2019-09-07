Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/` - Homepage - includes splash and index of some products
  + `Splash`
  + `PopularBrands`
  + `MostPopularItems`
  + `NewLowestAsk`
  + `NewHighestBid`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/products` - Index of products
  + `ProductsIndex`
+ `/products/new` - List a new product for sale
  + `CreateProductForm`
+ `/Products/:productId` - Product show page. Include buy and sell buttons
  + `ProductShow` - Display historical data and charts.
+ `/Products/:productId/edit` - Edit a product that I have listed for sale
  + `EditProductForm`
+ `/followinglist/` - Basically my shopping cart but cannot buy all at once.
  + `FollowingListComponent`
+ `/portfolios/:id` - A specific user's portfolio   
  + `PortfolioShow`
