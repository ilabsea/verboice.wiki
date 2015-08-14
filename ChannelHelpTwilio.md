# Twilio

[Twilio](www.twilio.com) is a cloud based tool that allows software developers to programmatically make and receive phone calls and send and receive text messages using its web service APIs. Twilio's services are accessed over HTTP and are billed based on usage.

## Creating a Twilio account

Before configuring a Twilio Channel, you'll need to create a Twilio account. Head over to [Twilio](https://www.twilio.com/try-twilio) and create a new account to start using the service. You will start with a [trial account](https://www.twilio.com/help/faq/twilio-basics/how-does-twilios-free-trial-work), which may be enough for testing, but later you might want to [upgrade to a paid account](https://www.twilio.com/user/billing/upgrade).

Once you are [getting started](https://www.twilio.com/user/account/voice-sms-mms/getting-started), choose to _Get your Twilio number_, making sure it has Voice capabilities enabled. You can read more about getting your first Twilio number on the [Twilio basics FAQ](https://www.twilio.com/help/faq/twilio-basics/how-does-twilios-free-trial-work).

## Configuring a Twilio Channel

To configure a new Twilio Channel, go to the _Channels_ tab and choose to create a new _Twilio Channel_. Once on the channel settings, you need to fill:

* Name: A friendly name for the channel, so you can identify it.
* Call flow for incoming calls: The call flow, defined in the Call Flow section of a Project, that will be executed when a call is _received_ by Verboice via this channel.
* Account SID and Token: Your Twilio API Credentials. You may find them under the option _Show API Credentials_ in your [Twilio Voice, SMS & MMS page](https://www.twilio.com/user/account/voice-sms-mms).
* Number: Twilio phone number associated to this channel.
* Limit: Number of concurrent outgoing calls; by default 1.

After a few minutes, in the Channels section, the gray icon next to the newly configured Twilio should turn green, indicating that configuration was successful.

## Working with trial accounts

Note that if you are working with a Twilio trial account, you need to [**verify**](https://www.twilio.com/user/account/phone-numbers/verified) a phone number before placing a call to it; also, you may call only to phones in a [limited set of countries](https://www.twilio.com/user/account/settings/international).

These restrictions are removed once you upgrade to a paid account.

