## Features Implemented in the Prototype
1) Existing Admin User [ login using "admin/admin" ]
2) Admin can create Managers/Customers [ login->home page->click Admin link -> able to CRUD on Managers,Customers and products) ]
3) Existing Manager or created by above admin user can log in.and can traverse to[ login->home page->click Manager link -> able to CRUD on Customers,products) ]

### Testing User To User Relationship(one of the Use cases) Following other users
1. register user1 and user2.
2. login as user1, Click Profile link on Home
3. Click Following, following page will load
4. click search icon
5. user2 will be listed
6. select user2 and click "follow Users"
7. Now logout and login as User2
8. goto profile page
9. click followers link
10. user1 will be listed

### Testing User To Domain Relationship
1. login as user1
2. search for product.
3. click on the desired product in search page
4. Detail page will be loaded
5. Click either add to cart/add to wishlist/add review
6. logout and login
7. click profile link in home page
8. click "your reviews" or "wishlist" or" cart
9 The operation done at step 5 will be reflected.

