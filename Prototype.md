## Features Implemented in the Prototype
1) Existing Admin User [ login using "admin/admin" ]
2) Admin can create Managers/Customers [ login->home page->click Admin link -> able to CRUD on Managers,Customers and products) ]
3) Existing Manager or created by above admin user can log in.and can traverse to[ login->home page->click Manager link -> able to CRUD on Customers,products) ]
4) Manager/Admin can CRUD Customers
5) A manager can block/unblock existing customers to log in.
6) An anonymous user can search and view products. trying to add review/cart will redirect the user to login page.
7) A customer can search, view products. 
8) A Customer can add products to wishlist, cart, checkout and place order.
9) A customer can CRUD products in wishlist, reviews that are given by oneself
10) A customer can send message to managers regarding a query  with any services and any/all of the managers can see and reply to the customers' message
11) A customer can see other customers limited profile with their name and their reviews.
12) A customer can have default and secondary addresses and payment information 
13) Products can be searched by names in a search box or using categories and sub categories
14) Search Results are paginated for both searches based on categories and some grocery product.

### Testing User To User Relationship(one of the Use cases) 
#### Following other users
1. register user1 and user2.
2. login as user1, Click Profile link on Home
3. Clicking on the link "Following", "following" page will load
4. click search icon
5. user2 will be listed
6. select user2 and click "follow Users"
7. Now logout and login as User2
8. goto profile page
9. click followers link
10. user1 will be listed

### Testing User To Domain Relationship
1. login as user1
2. search for a product.
3. click on the desired product in search page
4. Detail page will be loaded
5. Click either add to cart/add to wishlist/add review
6. logout and login
7. click profile link in home page
8. click "your reviews" or "wishlist" or" cart
9 The operation done at step 5 will be reflected.

