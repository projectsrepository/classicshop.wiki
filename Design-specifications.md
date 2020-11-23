## Design specifications and screenshots of the GUI 


We would normally start at the index page (Home) where besides some extra information and stuff (a radio link, an embedded Facebook feed included, etc.), it has the possibility to choose from two ways of accessing the catalogue of records. I decided two do this as both ways were interested to me and wanted to give more possibilities to the user. I have noticed that some known web pages do also this as sometimes there is more than one way to get to Rome. All pages with a navigation bar and a search bar have the possibility to search for records by either going through catalogue or the search bar, both of which in the navigation bar. The main difference between them is that using the catalogue, it will take a detour that will take you to the info page of the chosen album and once there, you have to click in the “add to cart” button, which will take you to the page searchbox , which is where the shopping cart actually takes place and albums can be added to the cart. If instead of going through catalogue, we use the search bar, then we will end up directly in the searchbox page. The other main difference is that I have used different queries for either one of these two possibilities: the catalogue page has a select query with a drop down selector for the music period and two input elements that ONLY take correct and full words: last name or country of composer. On the other hand, when using the search bar, it is not as strict. You can type only a few letters of either the first or last name, country or name of album and it will produce the same options as if completely written (it is some sort of autofill). This was done with LIKE and percentage signs around the words. For example, if you type “moz” or “ge”, it will produce albums from Mozart or Germany.
***

![searching](https://user-images.githubusercontent.com/74259862/99976059-a5d83680-2dab-11eb-9970-1a3ccdb73315.png)
_**Home page.**_


***


![catalogue](https://user-images.githubusercontent.com/74259862/99980968-7d533b00-2db1-11eb-9a5f-83a48bcf4dc3.png)
_**Catalogue page**_


***


![album](https://user-images.githubusercontent.com/74259862/99981019-8ba15700-2db1-11eb-8504-93af193f1b83.png)
_**Example of an album page after clicking a hyperlink in the catalogue page**_


***
