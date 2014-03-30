LMS uses templates to send e-mail to users, for instance :
* When a new user is created.
* When the password of a user is reset.
* When a user requests a leave, an e-mail is sent to its manager.
* ...

You can change the content of these e-mails, by modifying the files into the <code>application/views/emails</code> folder. Provided your respect the syntax of CI template system  (see http://ellislab.com/codeigniter/user-guide/libraries/parser.html).

# Migration considerations

If you've modified these files, remember to backup them prior any upgrade of LMS.