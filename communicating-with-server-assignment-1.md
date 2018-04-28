# Assignment - Google autocomplete search [Link](https://developers.google.com/places/web-service/query)

Create one project on google console enable api's related to auto complete, generate api key and use this url for searching 

"https://maps.googleapis.com/maps/api/place/queryautocomplete/json?key=%s&input="

##  Create one application for auto complete search with following screens

1.  Search Screen
- Here user will enter the text to be searched and click on search button, After clicking on search check whether user has entered something in edit box and also check for network connectivity, otherwise show appropriate error.
If all condition satisfy move to second screen i.e. listing screen with data user has enetered
![search](https://github.com/Satender1695/Android-Training/blob/master/screenshots/search.png)

2.  Listing Screen
- Request the google server to get the autocomplete data and display all the data in the list format as shown in the screenshot below
- For each result you will get main text and secondary text, display both on the card as shown
- For card color if result is valid then show green background otherwise show red background. Valid means if that result id is coming from server
- After displaying results, if user click on any valid card then user will be moved to detail screen to show full detail.

![search_listing](https://github.com/Satender1695/Android-Training/blob/master/screenshots/search_listing.png)

3. Detail Screen
- Here user will hit another google api get place detail that user has clicked previously from [here](https://maps.googleapis.com/maps/api/place/details/json?key=API_KEY&placeid=PLACE_ID)
- After getting detail from server show all details you get like website, phone, address, name , logo etc

![Screenshot_20180411-173954](https://github.com/Satender1695/Android-Training/blob/master/screenshots/Screenshot_20180411-173954.png)

NOTE :: Build logo url using this link "https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&key=API_KEY&photoreference=PPHOTO_REFERENCE"

See the attached apk file for reference

