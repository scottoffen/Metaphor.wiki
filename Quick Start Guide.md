So you want to write REST services using Perl? I can't say I blame you, it's pretty darn cool. Here is the bare minimum you need to know to use Metaphor.

## Copy the Metaphor Files To Your Web Server ##

Put the modules where you can access them from your script. The modules are written in pure Perl with minimal dependencies, making it easy to copy them into your Perl `/lib` folder, if you'd like. (Just make sure you put them in `/lib/Metaphor`, right? Right.)

### On A Virtual Host? ###

Maybe you can't copy them into the `/lib` folder because you are on a virtual host. That's okay! Put them in a non-web-accessible folder (typically a sibling folder to the websites document root, I like to call mine `/modules`).

Doing it this way means you'll need to add this folder to the `@INC` manually. There are a couple of ways to [add folders to the `@INC`](http://perldoc.perl.org/lib.html), but my preferred method is to put this snippet close to the top of my script.

```perl
BEGIN
{
	unshift(@INC, '/home/username/modules');
}
```

> Technically this doesn't *need* to be near the top of your script, that's just where I put it because I think the code reads better that way. 

## Create A Simple REST Service ##

Create a Perl script and make sure it is executeable an/or can be executed in the directory it's in. If you're using Apache, either use the `+ExecCGI` directory option, or place it in a `ScriptAlias` folder. See [this tutorial on Dynamic Content](http://httpd.apache.org/docs/2.2/howto/cgi.html) for more details.

The only module **required** in the script to make it a REST service is `Metaphor::REST`.

Your routes should be wrapped in an [`eval` block](http://perldoc.perl.org/functions/eval.html "In Perl, it's not evil!"). This is used to trap any and all errors thrown and return suitable REST responses for them, rather than letting Apache return a useless script error.

>The `eval` block will fail at compile-time if you've got errors - syntax, missing modules, etc. - in your script. However, if a **runtime** error occurs in the `eval` block - even normally fatal ones - the script carries on running. We use this to our advantage later on.

### Rest Service Template ###

My template for a REST service looks like this: 

```perl
#!/usr/bin/perl -T
use strict;
use warnings;
use CGI qw(:standard);

#----------------------------------------------------------------------------------#
# Initialization                                                                   #
#----------------------------------------------------------------------------------#
BEGIN
{
	$| = 1;
	unshift(@INC, '/home/username/modules');
}
#----------------------------------------------------------------------------------#


#----------------------------------------------------------------------------------#
# Configuration                                                                    #
#----------------------------------------------------------------------------------#
use Metaphor::REST;
#----------------------------------------------------------------------------------#


#########################################||#########################################
eval
{
	# routes go here
}
#########################################||#########################################
```

Each route will be evaluated in the order it appears in the `eval` block. The first matching route will have the associated code block executed, after which the script will exit. If an exception is encountered (or intentionally thrown), it will be caught and a REST response will be returned that includes information about the error.

If a suitable route is not found, a default 404 error is returned. If you don't want to use the default 404, you can include a *catch all* route as the last route in the `eval` block, and provide a more acceptable response.   

## Route Requests To Code Blocks ##

Requests are routed to code blocks using the `Route` syntax, which follows this very simple pattern:

```perl
Route { patterns to match } => sub { code to execute for this route };
```

### Matching Patterns ###

The `{ patterns to match }` should be a hashref(http://perldoc.perl.org/perlref.html) where each key is a key expected to be in [`%ENV`](http://perldoc.perl.org/Env.html "The Perl Environment Hash"). The value of each pair should be a [regular expression](http://perldoc.perl.org/perlre.html "Need a refresher? Don't be ashamed!") (or an [arrayref](http://perldoc.perl.org/perlref.html) of expressions) that should match that environment variable value. Only the specified keys are matched, and it's only considered a match if every key specified has a regular expression that it matches.

For example, in order to route all `GET` traffic sent to `http://www.example.com/services/users.cgi/list`, you would have the following route in your `user.cgi` script:

```perl
Route { REQUEST_METHOD => qr{^get$}i, PATH_INFO => qr{^/list$} } => sub
{
	# code to execute goes here
};
```

>Just as routes are evaluated in the order they are included in the script, the regular expressions will be tested in the order they are listed in the array, only stopping when one of them matches or it runs out of expressions to test.

### Executing Route Code ###

The code block executing for the route has two parameters sent to it by default. The first is a copy of the patterns hashref, but the value for each key now contains the [capture group](http://perldoc.perl.org/perlre.html#Capture-groups) (or an arrayref of capture groups, if there were multiple in the matching regular expression).

The second parameter contains a hashref of the data sent in the payload of the request (if any). Using the `Content-type` HTTP header as a guide, it will attempt to parse out form data, JSON, XML and YAML into an anonymous data structure.

Access these two parameters in your route like this:

```perl
my ($captured, $content) = @_;
```

So, if we wanted our same route as above to match on both `GET` and `HEAD` requests, but behave slightly differently depending on which was used, we would write our route like this:

```perl
Route { REQUEST_METHOD => [qr{^(get)$}i, qr{^(head)$}i], PATH_INFO => qr{^/list$} } => sub
{
	my ($captured, $content) = @_;

	if ($captured->{REQUEST_METHOD} =~ /^get$/i)
	{
		# respond to a GET request
	}
	else
	{
		# respond to a HEAD request
	}
};
```

## Responding To Requests ##

In most cases, you'll want to respond to routed requests.  Metaphor makes this easy by exporting the `SetContent` method into your script. Using this allows your script to be very flexible in how it can respond to requests.

Only one parameter is required, and that is the data to send in the response - usually in the form of a hashref.

### Content Negotiation and Extensions ###

Metaphor has built in support for [content negotiation](http://en.wikipedia.org/wiki/Content_negotiation) and [extensions](http://programmers.stackexchange.com/questions/139654/rest-tradeoffs-between-content-negotiation-via-accept-header-versus-extensions). The optional second parameter to `SetContent` defines how you want the data to be represented in the response. Valid values are:

| Value   | MIME Type          | Representation |
|---------|--------------------|----------------|
| default | application/json   | JSON           |
| text    | text/plain         | Text           |
| json    | application/json   | JSON           |
| xml     | text/xml           | XML            |
| appxml  | application/xml    | XML            |
| yaml    | text/yaml          | [YAML](http://www.yaml.org/ "YAML Ain't Markup Language") |
| appyaml | application/x-yaml | YAML           |

You can use pattern matching on the route to determine if extensions are being used to define the representation, or, if no value is passed, the `Accept` HTTP header is scanned for a match from among the known MIME Types (listed above) and selects the first one it finds. If no match is found in the `HTTP_ACCEPT` header, the default value is used.

This will both set the `Content-type` header in the HTTP response and encode your data in the appropriate representation.

### Character Encoding ###

The final optional parameter supplies the [`charset`](http://www.w3schools.com/html/html_charset.asp) option on the `Content-type` header. This will only be used when a content type is also provided as a parameter, and it has no default. If no value is passed it will simply be omitted.

## Sample Service ##

Putting all the pieces together results in a simple test REST service. Making sure you can get this to run before trying to build your own services will help you to troubleshoot any problems you encounter in the future.

```perl
#!/usr/bin/perl -T
use strict;
use warnings;
use CGI qw(:standard);

#----------------------------------------------------------------------------------#
# Initialization                                                                   #
#----------------------------------------------------------------------------------#
BEGIN
{
	$| = 1;
	unshift(@INC, '/home/username/modules');
}
#----------------------------------------------------------------------------------#


#----------------------------------------------------------------------------------#
# Configuration                                                                    #
#----------------------------------------------------------------------------------#
use Metaphor::REST;
#----------------------------------------------------------------------------------#


#########################################||#########################################
eval
{
	Route { REQUEST_METHOD => qr{^(get|head|post|put|delete)$}i, PATH_INFO => qr{^([^\?]+)\?.+} } => sub
	{
		my ($captured, $content) = @_;
		SetContent({ captured => $captured, content => $content});
	};
}
#########################################||#########################################
```