
In addition to the functionality and features provided by the Reference Storefront, the demo provides some additional capabilities and scenarios. The following is a breakdown of these demo features, but also includes some of the functionality provided by the Reference Storefront.

## Shopping Cart
+ Merge Basket - Browse products and add products to the cart as a guest and these will be merged with the contents of the authenticated basket upon login
+ Persisted Cart - The products in your basket will be saved for you upon return after a logout or the end of a session
+ Minicart is accessible from all pages
+ Update Product Quantities
+ View the applied discounts
+ Apply/Remove a Promo Code

## Products & Catalog
+ Browse product by Category Navigation
+ Search for products and refine results based on catalog attributes
    * Which attributes that are used as facets is managed within the Content Editor
+ Product Summary shows Base vs Adjusted Price with % savings, managed in Merchandising Manager
+ Product Details Page
    * Contains basic product information including stock level, pricing and mulitple images
    * Add to Cart with a quantity selection
    * Support for colour and size variations
    * Basic printer-friendly view
    * Accessories displayed based on Cross-Sell relationship in Catalog
    * Related Products displayed based on Up-Sell relationship in Catalog
    * (An example of existing related items can be found on the Wafflestomper crampon product: /shop/Crampons_crampons/Wafflestomper_aw109-15)
    * Most product data can be managed either in the Content Editor or the Merchandising Manager, but __Relationships__ and __Inventory__ data need to be managed in the Merchandising Manager
+ Inventory stock level is maintained at the product level and is drecremented when an order is completed. If a product reaches the stock-out threshhold, out-of-stock is displayed on the details page
    * If an product is out of stock, an option exists to sign-up for a notification for when the product returns in stock
+ List Price vs Sale Price Display
    * Ensure _Base Price_ has a higher value than _List Price_
    * Ensure _OnSale_ is checked
    * Deselecting _On Sale_ renders the List Price only
+ Gift Cards can be added to the basket in defined increments and shipped like any other product
    * Gift cards are managed in the catalog like other products

## Login & My Account
+ Register a new user account with an email address and password
+ _My Account_ accessible from top navigation
+ _My Account_ provides access to:
    * Address Book
    * Account Profile
    * Order History
+ Account Profile contains basic information on the user, including a _Main Outdoor Activity_ option which is used for personalization (more details in the Personalization section)
+ Address Book allows for multiple named addresses and the option to select one as the primary address
+ Order History provides a snapshot of recent orders within the last 30 days
+ A detailed order history can also be viewed, which contain all orders placed by the user
+ Basic order details are provided along with a printer-friendly view

## Checkout
+ Complete checkout process, with order confirmation
+ Select delivery options/addresses at the order level or at each individual line-item
+ Select shipping address from the user's Address Book
+ Select different shipping methods
+ Credit Card payment option only
+ Select billing address from user's Address Book


## Personalization
+ 

