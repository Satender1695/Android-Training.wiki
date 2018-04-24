
# FIRST PART - User on boarding process
Following are the screens need to be created

## 1. Splash
- This screen will come when user click on app icon - the launcher screen, It displays for 3 seconds after that there is a check whether user is logined or not (from shared preferences) 
NOTE :: This screen will not appear now i.e. if user presses back, screen only be shown on app launch

IF LOGGED IN      --> Directly go to screen number 5 (Dashboard)
IF NOT LOGGED IN  --> Go to screen number 2 (Enter email)
 
![splash](/uploads/94d8ab1bdcc2886f2cb18fa163b25441/splash.png)

## 2. Enter Email ID
- This screen is used for getting user email address, here user will enter his/her email and click next

ACTION ON NEXT CLICK --> Email will be checked for proper formatting. After that check in the database whether user with this email exists or not

IF USER EXISTS      --> Directly go to screen number 4 (Password)
IF USER NOT EXISTS  --> Go to screen number 3 (Register)

![enter_email](/uploads/b7a8f0a984323e85d956641c95e189ac/enter_email.png)

## 3. Register
- This screen is used for getting all user details, alos all fields are mandatory, check for password and confirm password also
After clicking on sign up the form is verified, after this user details will be entered in database and user will switch to screen number 5 (Dashboard)
NOTE :: Email is prefilled and non editable

![register](/uploads/ee7743fe84ad3256ba8b4aba79a10462/register.png)

## 4. Enter Password
- Here user will enter password, email will passed from previous screen, When user clicke don login both email and password will be verified from database if they are coorect then user moves to screen number 5 (dashboard) else display error

![password](/uploads/04b1da3e5d1ed39290bf282d5c045e5a/password.png)

## 5. Dashboard
- Here all the user detail is shown as shown in screen shot
NOTE :: When user moved to dashboard all the previous screens will be dismissed i.e. if user presses back button from here, then app will be killed only

![dashboard](/uploads/7726ab8ad00e1ada1c62c9b502ab9341/dashboard.png)