# Assignment - Google Image Search
[Reference](https://developers.google.com/custom-search/)

Use this 
https://www.googleapis.com/customsearch/v1?key=API_KEY&cx=008733068000644023346:eqlwl3brxma&enableImageSearch=true&disableWebSearch=true&searchType=image&q=SEARCH_QUERY

Try to build your own cx 

## Create one image search application with only single screen 

Empty Screen
![image_search_empty](/uploads/67f3c5152ae2ea41359549c4dcba6c2e/image_search_empty.png)

After searching
![image_search_listing](/uploads/5e2ea0fb31f7d90a45793c2f39b7ae63/image_search_listing.png)

## Functionality
- User has to type something in the search box after user cliked on searhc icon on keyboard, request will be sent on google server to fetch images
- After getting response form server parse it and show all the images in grid
- When user scrolls down and reaches end of grid then fetch next set of data using pagination
- As shown in screenshot on every image there is a green color download button
- When user click on green download icon image downloading will be started in background (Use service for that), when downloading completes green icon will be gone.
- When downloading finished and green icon gone if user click on image then image will be opened in full screen
- All the downloaded images will be stored in the external storage inside "search_images" directory.
- If user kill the app and restarted it again and search for the same keyword that previously searched and user has also downloaded images, then on those images download icon will not appear.
- So logic for download icon appearance is if that image is present in "search_images" directory then that icon will not come other wise it will come
- Multiple images can be downloaded simultaneouly
- Also is any image is downloading and user clicks on same image again, show alert to user "Downloading already in progress"

NOTE :: Use android services and broad cast receivers  