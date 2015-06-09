The following is a list of known issues for the demo:

+ __Variant pricing__ - Product details page shows the List Price of the main product and not the value contained in the variants (if they're different). To ensure this looks right in the demo, please make sure pricing for main product matches the variant prices.
+ __Back in stock Engagement Plan__ - Email does not send, but you can sign up and show the engagement plan that in progress in the Marketing Control Panel under Engagement Plans -> Commerce Connect
+ __Email Gift Card__ - Error is shown when attempting to email a gift card during the checkout process. Shipping a gift card works like any other product in the basket.
+ __Remove Cart Item__ - After a session expires, attempting to remove an item from the basket causes an error. During the same session, adding and removing items works correctly. You may experience this if you use a cart from a previous session.
    * Workaround: Open the Customer and Order Manager desktop tool and remove all baskets from the order system
+ __Sequencing Relationship__ - The sequencing of related products (cross and up sell items) does not affect the images on the site.
+ __Search Facets__ - In the current version, facets are always visible even if they are not relevant
+ __Section Headers (Top Categories)__ - The section order on the website appears to be randomly changing
+ __Language Selector__ - Currently an issue with language selection. Not all content has additional language data
+ __Internet Explorer__ - There are some rendering issues with IE. If a second browser session is required use a Chrome Incognito Window. If you install the Desktop Experience feature on the server, IE will render the site correctly. There are still some minor display issues with IE regardless.
+ ~~__URL Aliases__ - The page rendering for an item given a URL alias is wrong.~~
+ ~~__Experience Editor/Home Page__ - On the home, there are controls to personalize on the second tab. Because of an issue with the javascript, you can't access this tab while using the Experience Editor. These need to be accessed and personalized from the Content Editor under Display Details.~~