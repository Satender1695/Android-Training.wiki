![student_employee_fragment](/uploads/c99461b3a9fa8a631e6177c214a5caa3/student_employee_fragment.mp4)# Fragment assignment

- Create one activity in landscape mode, so as to utilise maximum screen width, Divide the screen in to two parts first parts contains students or employees listing and second part contains messages with that particular person, also there is one plus button on left side used to add employee or student detail, initially both are empty as shown below

![Screenshot_20180409-183403](/uploads/456cae2228995ae8001553cd23b7751d/Screenshot_20180409-183403.png)

- When user presses on plus button user will navigate to enter user detail screen, all the fields are mandatory to fill. Also user has to choose between employee or student if user chooses student then two more options will come up one is email and another is gender as shown below in screen shots. When users fills in all detail and save then user data will be sent to origin activity.

![Screenshot_20180409-183419](/uploads/400fb9b941454e39b73af89e2f8071ba/Screenshot_20180409-183419.png)![Screenshot_20180409-183432](/uploads/a6ba5fec6ce6116b3b0ac970561a8b8a/Screenshot_20180409-183432.png)

- When user data received on listing one card will be created for employee or student as shown below. NOTE design for both student and employee is different, white oen for student and another one for employee.

![Screenshot_20180409-183531](/uploads/16c7f9d77d71593d83006a1d68d0c23b/Screenshot_20180409-183531.png)

- On listing screen when user press on any close icon then that user will be removed, also when user presses edit icon the form will open with user data prefilled, and when users saves that data existing user details will be updated.

- Also when user presses on any card then on right side one fragment will be attached with user detail and one edit box in bottom where user can send message as shown below

![Screenshot_20180409-183537](/uploads/91858cfca6ae5d524f896dbbfd6846b5/Screenshot_20180409-183537.png)

- After entering message and pressing the message will be stored and displayed against that user, now if another user card clicked and message will be sent.

NOTE :: Implement this by using fragments, also use recycler view for listing user cards and messages, also latest messages will come at bottom always

See the attached video for proper flown http://git.finoit.com/Android/Android-Training/blob/master/student_employee_fragment.mp4
