## Use case ##

This program was build to provide a strong password which can be stored in the gestionnary.
The password will be really complicated on purpose, the password is not supposed to be memorized.
On the other hand some options can set a password easier in order to use it without the gestionnary.

In some case you can provide a password to the program in order to test it.
The program will give some grades from 0 to 5. Getting 5/5 means that your password is safe.
The grades given will be relative to the password, meaning that even if a password is short he can have a good grade (the scale adapts itself to the length of the password) Keep in mind that a bigger password is usually safer than a short one.

The program can use 822 different characters to build a password of any length. 
It also uses a dictionnary of 6168039 common words and passwords to check if a password is not too easy to find.



## Usage ##

Below is how you would do what is described in the [Use case] section.

We advise you to read the program's help for more information (and
more options).

Parameters you must supply are written as

		   <parameter>

By default a password with a length of 12 will be created. It will use every characters available (822)

		   python GenerateurMdp.py
> Here is the best password we found with the given conditions : "ŉǪ̇ʃˎǁƗĻ[˥Ǳˆ". His mark is 4.99992692/5.0

That's it!
