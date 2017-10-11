## requirments

1. User could add alert.
   1. User could add whatsapp alert
      1. User could chose one or more contact to send whats up messages.
      1. System must check if chosen contact has a whats up profile
   1. User could add sms alert
      1. User could chose one or more contact to send sms messages.
   1. User could add e-mail alert
      1. 1. User could chose one or more contact to send e-mail.
1. User could sign up
   1. User should have unique username/e-mail
   1. User should have password
      1.Password should be at least 8 charters.
   1.User information should be stored at local db.
1. User log on and log out.
1. User could delete an alert.
1. Runing background service checks if alert situation happens.
   1. Background service starts with boot
   1. Background service checks the alert every one minute (if Broadcast receiver can catch it)


6. if mail option is choosed ui should let yo write an e-mail adress
7. if a user desire more than one contacts or e-mail adress it should be o a database
8. App should have login activity
9. login should be checked over local db (in future over GMAIL athtencation)