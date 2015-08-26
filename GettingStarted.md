# Getting Started

This wiki page will guide you through setting up a SIP number to answer and make calls with a simple workflow.

## Create an account

* Point your browser to http://verboice.instedd.org
* Click on the "Sign up" link at the bottom
* Enter your email, a password and a password confirmation
* Hit the sign up button

[Video: How to setup an account](https://www.youtube.com/watch?v=h0anFY-zvG8)

## Create an application

We will create an application which, when called, will say "Hello World".

* In Verboice, click on the "Applications" tab
* Click "Create a new Application"
* For the name of the application type: Hello World
* Select "Use a custom flow" from the dropdown that says "Use a callback url"
* Click the "answer" link
* Click the "say" link
* In the text for "say" type: Hello World
* Click the "hangup" link

[Video: How to create a Hello World application](https://www.youtube.com/watch?v=HEpSAyI0PCA)

[Video: How to create a Health Tips application](https://www.youtube.com/watch?v=rb7izDxwjaU)

## Create a channel

To receive phone calls we will be using a SIP account from http://sip2sip.info, so if you don't have a SIP address there you will need to go there and get one.

Next we will tell Verboice to use this SIP address in your account:

* In Verboice, click on the "Channels" tab
* Enter a name for the channel, for example: mysip2sip
* Select the "Hello World" application from the dropdown: this tells Verboice to perform the workflow of that application when a call is received or made from this channel.
* Enter your sip2sip username
* Enter your sip2sip password
* Hit the "Create channel" button

[Video: setting Skype as a Verboice Channel](https://www.youtube.com/watch?v=lnmpyo7yfks)

## Calling the number

Now we will call that sip2sip number to hear "Hello World".

First we need another number from which to call, so you can go ahead and create another sip2sip account. In the following instructions we will call Verboice Number to the sip2sip number you configured in Verboice and User Number to the sip2sip number from which you will make the call.

Depending on your operating system we'll guide you through downloading a software to configure that second phone number and call the first one.

### Mac OsX

* Download Blink: http://www.apple.com/downloads/macosx/email_chat/blink.html
* Configure the User Number as described in http://icanblink.com/help.phtml#sip_accounts
* In the field where it says "Search Contacts or Enter Address" enter the Verboice Number and press Enter or click on the green telephone icon.
* You should hear a woman saying "Hello World"'

## Making calls from the number

Now we will make the Verboice Number call the User number.

From your project's Overview page, you can Enqueue new calls from Verboice. Choose the call flow you have just created, your sip2sip channel, and enter one or more phone numbers which will be called one by one by Verboice. Your SIP software should then ring and when picking up the call you should hear "Hello World".

To programatically enqueue a call, you can also issue an authenticated GET request to
`http://verboice.instedd.org/api/call?channel={ChannelName}&address={UserNumber}`, replacing {ChannelName} with the name you chose for the sip2sip channel, and {UserNumber} with the User Number.

## Interacting with external applications

There are many ways to interact with external applications.

The simplest is for an external application to expose some web service calls that expose the data needed by your call flow, and accept inputs as results. You can then add those web services into Verboice to retrieve data or send it to your application throughout the call flow. To do this, you must expose some information that will help Verboice find these web services and map the data it has to what they need.

See [[External Services]] for more information.

Back when we created the Hello World application we chose the "Use a custom flow" mode. You can also choose "Use a callback URL". Selecting this option will tell Verboice to issue an HTTP POST request to an URL, having the reply that request's reply tell Verboice what to do next, similar to how [Read more about Callbacks](http://www.twilio.com/|Twilio]] works. [[Callbacks).