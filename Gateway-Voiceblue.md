# Voiceblue Gateway Configuration

[Voiceblue Next](http://www.2n.cz/en/products/gsm-gateways/voip/voiceblue-next/) is a VoIP gateway developed by 2N, that can be used with a [[local installation|Installing]] of Verboice. To configure it to use with Verboice, follow the steps in this guide.

## Verboice channel

Create a new SIP Client channel in Verboice, with the following settings:

* Username and password: blank
* Number : 1234 (it can be anything but the same number must be used later)
* Limit : number of sim cards installed
* Domain: IP to the Voiceblue appliance, 192.168.1.2 by default
* Direction: both
* Register: unchecked

## Voiceblue settings

Voiceblue admin panel can be accessed by opening a browser and navigating to the Voiceblue's local IP, `http://192.168.1.2` by default. The default user is `Admin` and default password is `2n`.

Once in the admin interface, navigate to Gateway Configuration, VoIP Parameters, and set:
* SIP proxy (IP->GSM): Local IP to Verboice
* SIP proxy (GSM->IP): Local IP to Verboice

Note that you should ensure that your Verboice server has a static IP, otherwise you'll need to change this setting every time the IP changes.

### Receiving calls

The configuration above is enough if you just want to make calls using the Voiceblue appliance. If you also want to receive calls, go to Gateway Configuration, GSM incoming groups in the configuration menu and set:

* Mode: Accept incoming calls + dial tone
* Minimum digits in DTMF: 0
* Maximum digits in DTMF: 0
* DTMF dialing timeout: 0
* List of called numbers (bottom of the page) : Enter "1234" and click Add

Note that depending on the firmware version you are using, you may also need to configure GSM groups assignment, and ensure the incoming group you have just configured is mapped to the module you'll be using.

### Troubleshooting

On certain scenarios, we have identified issues with digit detection. The suggested steps are to upgrade the Voiceblue firmware to the latest version, set the input and output audio gain to +3 in GSM Basic Parameters, and uncheck all items from the Cinterion Modules Settings.