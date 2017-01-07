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

If you want to use a different range of characters than the 822 available, you can set different options.
Here with only capital letters :

		   python GenerateurMdp.py --upperCase
> Here is the best password we found with the given conditions : "HSJWVZKPTNCY". His mark is 4.9415875/5.0

You can also set the length of the password and avoid any duplicate.
Here with capital letters, numbers, a length of 16 and without any duplicate :

		   python GenerateurMdp.py --upperCase --number --duplicate 16
> Here is the best password we found with the given conditions : "THLS7B13U4N68MFR". His mark is 4.99827994/5.0

Now if you want to test your password, you can either give your password as a parameter or tip it secretly : 

		   python GenerateurMdp.py --testPassword MotDePasseMauvais
>Your password marks are 4.82/5.0 for the entropy, 2.65/5.0 for the dictionnary attack which gives 3.74/5.0 as a total. Keep in mind that those marks don't depend of the length of your password neither of the range of characters you choosed.
We must warn you that choosing a password with a range of characters of less than 62 is not recommended. You are currently using a range of 52 characters.

Note that you are warned the password is not safe.

		   python GenerateurMdp.py --testPassword
		   Password:

> Your password marks are 4.26/5.0 for the entropy, 5.0/5.0 for the dictionnary attack which gives 4.63/5.0 as a total. Keep in mind that those marks don't depend of the length of your password neither of the range of characters you choosed.

That's it!
