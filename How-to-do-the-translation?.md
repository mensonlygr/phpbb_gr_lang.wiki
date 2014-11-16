First of all I strongly suggest you to read this...
https://area51.phpbb.com/docs/30x/coding-guidelines.html#translation

I will assume that you have read it...

Here is what I do to translate...

In the zip that you will donwload there are 2 (two) folders.
One is en and the other is el.
In these folders exist the English and Greek translation files respectfully.

el folder contains the old translation of phpbb 3.0.x
en contains the English translation files of phpbb 3.1.x that needs to be translated to Greek/Hellenic.

So all I do is edit a file in the en folder and modify the values of it according to what I find in the el folder.

For instance.
I edit the file en/acp/bots.php

     vim en/acp/bots.php

In the array I find the key BOTS with the value "Manage bots"

     'BOTS'                          => 'Manage bots',

I try to find the same key in the el folder

     grep -r BOTS ../../el/*
     el/acp/bots.php:	'BOTS'				=> 'Διαχείριση bots',

And we see I've got results.
All I do now is I copy the Hellenic translation and paste it to the original one on en.

If there are no results Then I add my own translation. 