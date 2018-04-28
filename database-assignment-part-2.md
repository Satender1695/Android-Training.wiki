
# SECOND PART - User profile and like functionality

NOTE :: On all the screens mentioned below navigation drawer will be accessible

## Back button functionality - if user presses back button

Case 1 : If user is on dashboard screen and user presses back button twice under 3 seconds then user will be allowed to leave the app otherwise show toast "Press back again to exit"

Case 2 : If user is on screen other than dashboard screen and user presses back button then user will be moved to dashboard screen.

Case 3 : If navigation drawer is opened and user presses back button then navigation drawer will be closed.

# Following are the screens need to be created

## 5. Dashboard
- All the user detail will be displayed here, fetch the logged in user detail from database and display it here.

Functionality of various view clicks
*  Left Top icon or user slides screen from left - Navigation drawer will open as shown in screen number 6.
*  Right top icon - Edit profile screen will be opened i.e. screen number 7.
*  Circular blue icon with number displayed init - Likes screen will be opened i.e. screen number 10.

![dashboard](https://github.com/Satender1695/Android-Training/blob/master/screenshots/dashboard.png)

## 6. Navigation Drawer
*  All member details - all members listing will open as shown in screen number 9.
*  Likes - Likes screen will be opened i.e. screen number 10.
*  Log Out - Logout will be opened i.e. screen number 11.

![drawer](https://github.com/Satender1695/Android-Training/blob/master/screenshots/drawer.png)

## 7. Edit Profile
- Here all the user details is already filled, user is not allowed to change email address
- Clicking on right top calendar icon, date picker dialog is shown to user for selecting Date of Birth as show in screen number 8.
- After clicking on update new user data will be updated in to the database and user will be moved to dashboard screen with updated data
![edit_profile](https://github.com/Satender1695/Android-Training/blob/master/screenshots/edit_profile.png)

## 8. Pick Date of birth
- Check while selecting DOB that it shouldn't be less then 3 years
- This field is not mandatory

![select_dob](https://github.com/Satender1695/Android-Training/blob/master/screenshots/select_dob.png)

## 9. All member details
- Here all the users that are present in DB will be shown except the logged in user i.e. YOU.
USER CARD DESCRIPTION 
- Basic details will be shown email, first name and last name
- On Right side if user has any Date of Birth entered then its age will be calculated and displayed
- Like unlike button - if logged in user has liked that user then icon will be blue and text will be unlike else icon will be black and text will be like. Clicking on this button will like or unlike the user and update the same in the DB
- Total likes - This is the number that you have to fetch from DB that how many users has liked and show the count.
![all_members](https://github.com/Satender1695/Android-Training/blob/master/screenshots/all_members.png)

## 10. Likes Listing
- Here all the user cards will be shown who have liked me.

![likes](https://github.com/Satender1695/Android-Training/blob/master/screenshots/likes.png)

## 11. Log out dialog
- Take confirmation from the user before logging out user
- If No, dismiss the dialog
- If Yes, log out the user from the app, clear all screens and move to screen number 2 i.e. enter email address screen

![log_out](https://github.com/Satender1695/Android-Training/blob/master/screenshots/log_out.png)