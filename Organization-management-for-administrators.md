to Alan
Would you consider changing the functionality at: https://stl.movementmatch.org/org.php?orgid=23 such that if the email address were changed, and the new email address existed, that it would change the "parent" of the org to the app_user of the new email address?

**

I was trying to think about how to implement this functionality. The requirement (to me) is that an administrator of the site, may want to edit an organization, and then switch the user that is associated to that organization, so it will show up for that user instead of for the administrator. I am betting we will need some sort of way to switch the user for an organization for a variety of reasons and use cases.

In thinking about how to do this, I thought we would maybe add a drop down list to the top tab of the organization management page if the user is an administrator. The drop down would display the users set up on the site, allowing the administrator to switch the user from one person to another. (See the screen shot mockup at the bottom of this posting.)

This is easy to do, however, it presents a little confusing interface because typically this page has been used to edit the characteristics of the user and the organization at the same time. So if I am a normal user, I can change my email address at the same time as adding characteristics to my organization.

But if I am an administrator, the use case is different. Once the user is set up, an administrator is less likely to be editing characteristics of the user (like name, email address, and password.) So in order to make this screen more clear to what the administrator is using it for, I propose disabling the email address, and removing the password update fields entirely.

If the administrator is wanting to edit the user data, they can always do so by going to the "Users" tab of the menu.

If the user is not an administrator, no changes are proposed to how the organization page looks and works, this proposal is only for administrators.

The proposed changes are pretty simple to do, but I just wanted to vet them before going forward. If someone thinks of a better way to accomplish the same functionality, please provide feedback.

![Organization Management](https://mmuat.movementmatch.org/orgmanagement2.png)