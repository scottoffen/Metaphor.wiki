Metaphor encourages the [separation of concerns](http://en.wikipedia.org/wiki/Separation_of_concerns) by providing (a) patterns for encapsulating data access business logic in Perl modules, and (b) patterns for exposing resources (the data) externally via web services.

```
      RDBMS        |         Perl Modules and Services
+--------------+   |   +--------------+       +--------------+
|   Database   | <-|-> | Data Modules | <---> | Web Services |
+--------------+   |   +--------------+       +--------------+
                   |
```

This tutorial will demonstrate those patterns by walking you through creating and exposing a simple example resource (a table in a MySQL database) via a RESTful interface.

### Intended Audience ###

- You should be familiar with the [Perl programming language](https://www.perl.org/) at an intermediate level (or a beginner who is *very* adept at looking things up that they don't understand).

- You should be familiar enough with [MySQL](http://www.mysql.com/) to authenticate to a schema, create a table and follow along with simple `select`, `insert`, `update` and `delete` statements.

- You should be familiar with the principles of [ROA]((http://en.wikipedia.org/wiki/Resource-oriented_architecture)) and making `REST` requests.

- You should be familiar with the [JSON](http://www.json.org/) data-interchange format.

> The [Postman Chrome extension](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm/details?hl=en) is an excellent tool to use during the development and testing of your RESTful API. I would highly recommend using it.

### Environment Expectations ###

The tutorial assumes several things about your environment. If your environment differs from these expectations, the tutorial steps may also differ slightly for you. It is your responsibility to know where your environment differs and how those differences impact you.

1. [Apache HTTP Server](http://httpd.apache.org/) version **2.2** or higher using VirtualHosts
2. MySQL version **5.0** or higher
2. Perl version **5.8.8** or higher
3. [CGI.pm](http://perldoc.perl.org/CGI.html) version **3.63** or higher
4. FTP and an FTP client or other access to a web server

> Earlier versions of CGI.pm did not fully support [HTTP request methods](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) beyond `POST` and `GET`.

### Protecting Your Passwords ###

When storing passwords in `Metaphor` configuration files, we don't want to store them in plain text - even if those files won't be publicly accessible. `Metaphore::Database` and `Metaphor::Mailer` both expect passwords to be provided as base64 encoded strings. Here are a few suggestions to help you manage that expectation.

- Find a nice [base64 encoder](http://lmgtfy.com/?q=base64+encoder) on the internet and use it to encode your passwords.

- **Download my [HTML/Javascript Base64 Encoder/Decoder](https://gist.github.com/scottoffen/1e161e0a214fde8011a9) and open it in a browser. No web server needed, and it keeps a history of all the encoding/decoding you have done in that session.** *I might have a bias towards this one.*

- Use Perl's [**`MIME::Base64`**](http://perldoc.perl.org/MIME/Base64.html) module and write a short script to do any encoding or decoding you need.  

- Modify `Metaphore::Database` and `Metaphor::Mailer` to use a different encoding scheme - possibly using `Metaphore::BaseX` - and a short Perl script to do your encoding and decoding for you.

> For security, I would recommend using the last option. However, during development, the second option is my preferred method.

# Initial Project Setup #

The first thing you'll want to do is decide on a namespace for the data access modules you'll be creating.  For the purposes of this tutorial, we're going to use the namespace **`Example`**.

## The Database ##

### Information Needed ###
 
You will need the following information about your database on hand:

- **Host:Port** This will just be `localhost` if your web server and database server are on the same physical hardware.
- **Schema** The schema of the database you are going to use.
- **Username** The username of the database user you are going to use to access the schema. This user should have access to the database and - at a minimum - have `insert`, `select`, `update` and `delete` privileges on the table we are going to create. 
- **Password** This should be the password for the database user, base64 (or otherwise) encoded.

### Table: Users ###

We are going to create a simple table for users. In addition to a unique id (we'll be using a 36-character [GUID](http://en.wikipedia.org/wiki/Globally_unique_identifier)) and the users first and last name, we will also want a flag indicating that the user is active or inactive, an email address for the user which will double as a username, and a password. Since we want to protect our users passwords, we're going to use a one-way encryption algorithm - via `Metaphor::Encryption` - and store the salt used in the encryption so we can use it again later.

```sql
CREATE TABLE IF NOT EXISTS `Users` (
  `Id` CHAR(36) NOT NULL,
  `FirstName` CHAR(50) NOT NULL,
  `LastName` CHAR(50) NOT NULL,
  `Email` CHAR(255) NOT NULL,
  `Password` CHAR(60) NOT NULL,
  `Salt` CHAR(22) NOT NULL,
  `IsActive` TINYINT(1) NOT NULL DEFAULT 1,
  PRIMARY KEY (`Id`),
  UNIQUE INDEX `Email_UNIQUE` (`Email` ASC))
ENGINE = InnoDB
```

## Directory Structure ##

We want to keep our custom Perl modules and `Metaphor` configuration files outside of our website document root. For our purposes, we'll create a sibling directory to our document root and call it `/modules`. In general, I like to put the `Metaphor` modules here as well, instead of installing them globally.

We'll also want our web services to be in a `ScriptAlias` directory. I like to create one as a child to my document root and name it either `/services` or `/resources`, but if you lack the knowledge or capability to do that on your server, you can just use the default `/cgi-bin` folder. 

The parent folder for all of this assumes you are running Apache on a *nix-based server using VirtualHosts. Replace [username] with the username for the desired virtual host, and your folder tree should look like this:

```
/home/[username]
	/modules
		/Metaphor/
		/Example/
		/config.json
	/www [document root]
		/assets
			/css
			/images
			/js
		/services
```

> If you are and administrator using [WHM and cPanel](http://cpanel.net/), [here are some resources](https://gist.github.com/scottoffen/ae48162bcf00c8194532) to help you figure out how to create the `ScriptAlias` directories so that they won't be overridden.

### Mail::RFC822::Address ###

While I find the [`Mail::RFC822::Address`](http://search.cpan.org/~pdwarren/Mail-RFC822-Address-0.3/Address.pm) module incredibly useful, it often isn't available. So I keep a copy of it in this repository. If you need it, too, add the file and folder structure `/Mail/RFC822/Address.pm` in the `/modules` directory. `Metaphor::Mailer` depends on this module to do email address format validation.


## Metaphor Configuration ##

Configuration of `Metaphor` is managed via the `Metaphor::Config` module. While the module gives us complete flexibility in where and in which format we store our configuration, we're going to use the easy default, which is putting a JSON file named `config.json` in our `/modules` directory.

**config.json**

```javascript
{
	"logging"  :
	{
		"dir"  : "../logs"
	},
	
	"database" :
	{
		"default" :
		{
			"host"     : "[your-host-and-port]",
			"schema"   : "[your-schema-name]",
			"username" : "[your-database-user-name]",
			"password" : "[your-database-user-password-base64-encoded]"
		}
	}
}
``` 

Replace the bracketed placeholders with your data, and our configuration is ready to go!

# Data Access Modules #

All of our data access modules are going to set up very similarly.  Here is the basic container we will be putting everything in.

**`/Common/Example/User.pm`**

```perl
package Example::User;
our $VERSION = '1.0.0';

#########################################||#########################################
#                                                                                  #
# Example::User                                                                    #
# © Copyright Information and Link To Authors Site Goes Here                       #
#                                                                                  #
#########################################||#########################################


#----------------------------------------------------------------------------------#
# Pragmas and modules to use                                                       #
#----------------------------------------------------------------------------------#
	use strict;
	use warnings;
	# etc.
#----------------------------------------------------------------------------------#


#----------------------------------------------------------------------------------#
# Global Variables                                                                 #
#----------------------------------------------------------------------------------#
	# At a minimum, we will put variables here that describe the database table(s)
	# we're using and define some common regular expressions for data validation.
#----------------------------------------------------------------------------------#

# Our methods will go here

1;
```

Our module functions are broken up into three types:

1. Create/Save/Delete
2. Public Property Accessors
3. Convinience Functions

We'll dive into each of these types as we go along. You might also want create some private functions, depending on the needs of the resource, but we won't go into that here.

## Pragmas and Modules ##

For the `Example::User` module, here is what our modules section will look like.

```perl
#----------------------------------------------------------------------------------#
# Pragmas and modules to use                                                       #
#----------------------------------------------------------------------------------#
	use strict;
	use Common::Database;
	use Common::Encryption qw(:all);
	use Common::Logging;
	use Common::Util;
	use Scalar::Util qw(blessed);
	use parent qw(Common::Simplify);
#----------------------------------------------------------------------------------#
```