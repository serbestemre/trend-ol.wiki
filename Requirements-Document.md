# Preface
This project is just designed to improve and demonstrate my ASP.NET MVC knowledge therefore this website is not going to be supported by any payment system service API. Users/Customers will log-in to the website and they will be able to discover products, do shopping as virtually and rate products or will be able to write a comment. Users also will have a wish list that can be seen by other users if it is public. 

At the same time I will be both owner and developer of that website. While I am going to develop that project I am going to keep documentation up-to-date.

# User Requirements
* ## Functional User Requirements
######	Users
**Super Users:**  *Owner of the website*
-	They should have all privileges like:
-	They must accept the request of brand owner profiles.
-	They must be able to create, update, delete Admins, and Standard Users.
-	Only they can create, update, delete the categories.
-       Superusers must be able to create, update, delete any comments.

**Admins:**   *Brand owners.*
-	This type of accounts must be accepted by super users
-	They only must be able to create, update, delete their own products.

**Standard Users:** *Customers who want to order products.*
-	They should have only one wish list, and products those are in wish list must be saved and should not be lost when the user log out.
-	They must be able to write a comment or rate (like or dislike) any product.
-	Each standard user must only be able to edit or delete own comments.

###### Brands:
-	A brand must have a name and a tag may be defined by the brand owner.
-	Brands must have one Logo Image if it is not defined/uploaded then default brand logo will be attached.
	A brand can be managed only by one account.
###### Categories:
-	Categories can be created by superusers.
-       Categories may have sub categories.

###### Sub Categories:
-	Sub categories can be created by superusers.
-       Every sub category must belongs to one category.

###### Products:
-	Products must be created by brand owners.
-	Each product must belong to only one brand.
-	Products must belong to only one category
-	Products must belong to only one sub-category
-	Products must have a name.
-	Products may have a description.
-	Products must have size, color, price information.
-	Discount percentage can be defined by the owner of the brand.
-	Products may have plural pictures.
-	Products can be rated by the customers. (like or dislike)
###### Wish List:
-	Each customer must have only one wish list.
-	User can add desired products into their wish list.
-	Customers should be able to name their wish list.
###### Sale (Shopping Basket)
-	Customers should be able to order products by adding them into their shopping basket.
######	Comments
-	Each comment can be edited or deleted by the owners, brand admin or the super user.
