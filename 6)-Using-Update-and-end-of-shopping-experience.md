As previously mentioned, if all goes well the following page will pop up. It means the queries have been successfully sent without errors and it is de end of the road of the shopping experience.
***


![summary](https://user-images.githubusercontent.com/74259862/99984718-1b490480-2db6-11eb-813e-0f9bef33ddc8.png)
**_Image of the sent page after successfully registering and purchasing items._**


***
Finally, and in case there were already registered clients in the database, and we wanted to update an existing client’s address, we would click on the update account button in the top left corner of the registration page, which then would send us to the account.php page. There, we must type our client’s email and then type a new address. In this page, as in the registration and delete orders page, all inputs are inserted using SQL prepared statement and all is sanitized, filtered and validated. 

***


![update](https://user-images.githubusercontent.com/74259862/99984783-2ef46b00-2db6-11eb-98f1-0dd11c1be092.png)
_**Image of the update form found in account.php**_

***

And that is pretty much it. There are other features in this project like a contact form in the contact page which is also validated with a JavaScript function and with “HTML 5 required” but this should be ignored since we cannot set up Email accounts in Azure (or so I have been told). There is also a clock and a radio that will pop up when clicked but these are included to show skills and to practice. These are cool things to try but not part of the project.
I hope you all have a pleasant experience when using this app.
