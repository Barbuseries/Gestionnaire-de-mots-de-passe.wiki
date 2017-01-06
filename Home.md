# yapm

## Use case ##

Before showing you how to use the program, we must start by agreeing
on (i.e: imposing) some vocabulary.


This program supports multiple *user*s.
A *user* has access to *categories*.
In those *categories* reside key-value *pairs*.


To be a little clearer, let's say you are trying to store information
regarding your email.
This might be done in a number of ways, but the most straightforward
is to create an email *category*.


Inside your *category*, you may wish to add an address. This would be
a *pair* with key 'address' and value 'foo.bar@foobar.com'.
You may also want to store your email password.
This would be another *pair* with key 'password' and
value... something.

Therefore, when accessing your *category* email, you would get your
address as well as your password.


What happens if you have a secondary email address? Well, you would
have to do the same: create a new *category* and set *pair*s inside.


There is something else you can do, using only one *category*, which
is to use *tag*s.

Instead of setting *pair*s with general names such as 'address', you
could use a short key (i.e: a1), and tag it as 'address' and 'work'.
The same could be done for the other *pair*s.

Then, accessing your work email address and password would just be
asking for *pair*s with the *tag* 'work'.


## Usage ##

Below is how you would do what is described in the [Use case] section.

We advise you to read the program's help for more information (and
more options).

Parameters you must supply are written as

		   <parameter>

First, we must create a new user.
This is done with

	yapm --add-user <user>

Once your password has been chosen, you can connect.

	yapm --user <user>

Creating a category is simple.

	yapm --create-category <category>

If you wish to create multiple categories at the same time, you would
just append their name:

	yapm --create-category <category1> <category2> ...

Adding a pair is done with

	yapm <category> --set-pair <key>:<value>
	
(Note the ':')

So, adding 'foo.bar@foobar.com' to 'email' would be

	yapm email --set-pair address:foo.bar@foobar.com

Regarding the password, you may not want to type it directly on the
command line, which is understandable. More so as there is a way to do
just that.

	yapm <category> --set-pair <key>
	
As no value is specified, you will be prompted, as you would be for a
password.

This is exactly what we want to input our email password!

	yapm email --set-pair password

Displaying the content of a category is straightforward.

	yapm <category>

When accessing a specific pair, you must specify it's key.

	yapm <category> --get-pair <key>
	
(Multiple pairs can be accessed at the same time)

Now, regarding the second storing method, tags can be specified after
the value. If no tag is set, it has the tag 'None' by default.
Tags must be separated by a comma (',').

	yapm <category> --set-pair <key>:<value>:<tag>
	yapm <category> --set-pair <key>:<value>:<tag1>,<tag2>,...

When applying this to our example

	yapm email --set-pair a1:foo.bar@foobar.com:address,work p1::password,work

Accessing a pair through its tags is nearly the same as through its
key.

	yapm <category> --get-tag <tag>

If tags are separated by a comma (','), they are anded. If they are
separated by a space (' '), ther are ored.
Meaning

	yapm email --get-tag address,work password
	
Will display pairs with tags address *and* work, *or* with tag password.


That's it!
