## requirments

1. User could add alert.
   1. User could add whatsapp alert
      1. User could chose one or more contact to send whats up messages.
      1. System must check if chosen contact has a whats up profile
   1. User could add sms alert
      1. User could chose one or more contact to send sms messages.
   1. User could add e-mail alert
      1. User could chose one or more contact to send e-mail.
   1. ALert registrations of user should be stored in local db.
      1. User could reset all his alert registrattions
1. User could delete an alert.
1. User could sign up
   1. User should have unique username/e-mail
   1. User should have password
      1.Password should be at least 8 charters.
   1. User information should be stored at local db.
   1. User could change his  password.
1. User log on and log out.
1. Runing background service checks if alert situation happens.
   1. Background service starts with boot
   1. Background service checks the alert every one minute (if Broadcast receiver can catch it)