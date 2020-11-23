In case we had previously bought something and want to cancel, we would click delete orders and a small form would appear. In it, we type our client email, which automatically will delete all purchases of a client with that precise email. It will prompt a message that states: “If an order with that email existed, it has been successfully removed!”. This query was made using a subquery, i.e. a query inside another query. I did so for security reasons.

***

![delete](https://user-images.githubusercontent.com/74259862/99983495-96112000-2db4-11eb-8ab6-3e68e15e84de.png)
_**Image of the orders page where deletion of purchases from the database takes place.**_

***
When we click on the proceed to checkout button, we will find a registration form that looks like this:

***

![registration](https://user-images.githubusercontent.com/74259862/99983568-b04afe00-2db4-11eb-881a-83fd9d23887e.png)
_**Image of the checkout page where registration takes place or updating of an existing client’s address.**_

***

In this page, we will fill the form. All fields are mandatory to be filled as I have used HTML 5 required. Also, thanks to a JavaScript function made by me, all fields are checked for any mistakes: for example, the length of credit card and cvv number, email proper form, etc. The Posting form input to variables will be later trimmed of white space and it also removes any possible tags present. It will also be sanitized and validated and inserted into the database with a prepared statement, all done with PHP.

If all fields are filled correctly, a final page will open which indicates that the order and registration were correct. Also, a small summary of the purchase will appear in the page. This was done with an include file which has a PHP function. This page also has an include file that adds a footer at the bottom.

***


