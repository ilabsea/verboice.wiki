= Verboice API2 =

<<toc>>

== Libraries ==

There are some libraries for accessing this API in several languages:
  * Ruby: [[https://bitbucket.org/instedd/verboice-api-ruby]]
  * R: [[https://bitbucket.org/instedd/rverboice]]

== Sign in ==

{{{HTTP POST /api2/auth}}}

==== Required parameters ====

  * **account[email]**: login by email address
  * **account[password]**: password

Example request:

{{{HTTP POST /api2/auth}}}

{{{
{
  "account": {
    "email": "john@gmail.com",
    "password": "secret"
  }
}
}}}

Example response:

{{{
{
  "success": true,
  "auth_token": "QswTqzRAXbudR9szoZ5K",
  "email": "john@gmail.com",
  "role": 2
}
}}}

== Enqueue Call ==

This action enqueues a call in Verboice.

{{{HTTP GET /api2/call?channel=<channel>&address=<address>&email=<email>&token=<auth_token>}}}

or

{{{HTTP POST /api2/call}}} 

==== Required parameters ====

  * **channel**: the name of the channel in which to enqueue the call
  * **address**: the phone number or sip address to call
  * **email**: authentication email
  * **auth_token**: authentication token

==== Specifying a call flow to execute ====

These are the different ways to specify a call flow to execute:

  * Specify a **call_flow_id** parameter with the id of a call flow 
  * Speficy a **call_flow** parameter with the name of a call flow
  * Speficy the flow in the POST data as, for example, a [[http://www.twilio.com/docs/api/twiml|TwiML]]. In this case the project will be the one associated to the channel specified with the **channel** parameter, or can be overwritten by specifying a **project_id** parameter with the id of a project.

==== Specifying call variables ====

These can be specified with query parameters. For example, to define an "age" variable with value 38, you can do: 

{{{HTTP GET /api2/call?channel=<channel>&address=<address>&vars[age]=38&email=john@gmail.com&token=QswTqzRAXbudR9szoZ5K}}}

==== Optional time-related parameters ====

  * **schedule_id** or **schedule** to specify the schedule to use with and id or name, respectively
  * **not_before** to specify that the call must not be issued before a date (for example: '2012-01-02 10:11:12')
  * **time_zone** to specify a time zone for the previous parameter (for example: 'Buenos Aires')

== Get all contacts in a project ==

{{{HTTP GET /api2/projects/<project_id>/contacts.json?email=<email>&token=<auth_token>}}}

Example request

{{{HTTP GET /api2/projects/<project_id>/contacts.json?email=john@gmail.com&token=QswTqzRAXbudR9szoZ5K}}}

Example response:

{{{
[
  {
    id: 1,
    addresses: ["1543949458", "1543949459"],
    vars: {age: 38, "favorite color": "blue"}
  },
  {
    id: 2,
    addresses: ["1556948544"],
    vars: {age: 42}
  },
]
}}}

== Get a contact in a project given an address ==

{{{HTTP GET /api2/projects/<project_id>/contacts/by_address/<address>.json?email=<email>&token=<auth_token>}}}

Example response:

{{{
{
  id: 1,
  addresses: ["1543949458", "1543949459"],
  vars: {age: 38, "favorite color": "blue"}
}
}}}

== Update a contact's variable in a project given an address ==

{{{HTTP PUT /api2/projects/<project_id>/contacts/by_address/<address>.json?vars[var_name]=var_value&email=<email>&token=<auth_token>}}}

The PUT body must be empty, but must still be specified (with length 0). The response is the updated contact, as a JSON.

Example request:

{{{HTTP PUT /api2/projects/<project_id>/contacts/by_address/1543949458.json?vars[age]=39&email=john@gmail.com&token=QswTqzRAXbudR9szoZ5K}}}

Example response:

{{{
{
  id: 1,
  addresses: ["1543949458", "1543949459"],
  vars: {age: 39, "favorite color": "blue"}
}
}}}

== Update all contacts' variables in a project given an address ==

{{{HTTP PUT /api2/projects/<project_id>/contacts/all.json?vars[var_name]=var_value&email=<email>&token=<auth_token>}}}

The PUT body must be empty, but must still be specified (with length 0). The response is the updated contacts, as a JSON.

Example request:

{{{HTTP PUT /api2/projects/<project_id>/contacts/all.json?vars[age]=39&email=john@gmail.com&token=QswTqzRAXbudR9szoZ5K}}}

Example response:

{{{
[
  {
    id: 1,
    addresses: ["1543949458", "1543949459"],
    vars: {age: 39, "favorite color": "blue"}
  },
  {
    id: 2,
    addresses: ["1556948544"],
    vars: {age: 39}
  },
]
}}}

== Register new contacts ==

{{{HTTP POST /api2/projects/<project_id>}/contacts.json&email=<email>&token=<auth_token>}}}

Example request:

{{{HTTP POST /api2/projects/<project_id>/contacts.json?addresses[]=85512345678&addreses[]=85511555666&email=john@gmail.com&token=QswTqzRAXbudR9szoZ5K}}}

Example response:

{{{
{
  "success": ["85512345678"],
  "existing": ["85511555666"],
  "project_id": 1
}
}}}

== Deregister contacts ==

{{{HTTP DELETE /api2/projects/<project_id>}/contacts/unregistration.json?email=<email>&token=<auth_token>}}}

Example request:

{{{HTTP DELETE /api2/projects/<project_id>}/contacts/unregistration.json?addresses[]=85512345678&addreses[]=85512345679&email=john@gmail.com&token=QswTqzRAXbudR9szoZ5K}}}

Example response:

{{{
{
  "success": ["85512345678"],
  "non-existing": ["85512345679"],
  "project_id": 1
}
}}}

== List all reminder groups ==

{{{HTTP GET /api2/projects/<project_id>/reminder_groups.json?email=<email>&token=<auth_token>}}}

Example request:

{{{HTTP GET /api2/projects/<project_id>/reminder_groups.json?email=john@gmail.com&token=QswTqzRAXbudR9szoZ5K}}}

Example response:

{{{
[
  {
    "id": 1,
    "name": "Reminder group one",
    "addresses": ["85512345678","85512345679"],
    "project_id": 1,
    "created_at": "2013-04-4T02:28:56Z",
    "updated_at": "2013-04-24T02:28:56Z"
  },
  {
    "id": 2,
    "name": "Reminder group two",
    "addresses": ["85512345678","85512345679"],
    "project_id": 1,
    "created_at": "2013-04-4T02:28:56Z",
    "updated_at": "2013-04-24T02:28:56Z"
  }
]
}}}

== Create a new reminder group ==

{{{HTTP POST /api2/projects/<project_id>/reminder_groups.json?email=<email>&token=<auth_token>}}}

Example request:

{{{HTTP POST /api2/projects/<project_id>/reminder_groups.json?email=john@gmail.com&token=QswTqzRAXbudR9szoZ5K}}}

Example response:

{{{
{
  "id": 1,
  "name": "existing reminder group",
  "addresses": ["85512345678","85512345679"],
  "project_id": 1,
  "created_at": "2013-04-4T02:28:56Z",
  "updated_at": "2013-04-24T02:28:56Z"
}
}}}

== Register a contact to reminder group ==

{{{HTTP POST /api/reminder_groups/<id>/contacts.json}}}

==== Request arameter ====

  * **address**: the address to be registered to reminder_group.

Example request:

{{{HTTP POST /api/reminder_groups/1/contacts.json}}}
 * request body  **addresss=012999999**

Example response:

{{{
{
  "id": 1,
  "name": "existing reminder group",
  "addresses": ["012999999"],
  "project_id": 1,
  "created_at": "2013-04-4T02:28:56Z",
  "updated_at": "2013-04-24T02:28:56Z"
}
}}}

== Update a reminder group ==

{{{HTTP PUT /api2/reminder_groups/<id>.json?email=john@gmail.com&token=<auth_token>}}}

Example request:

{{{HTTP PUT /api2/reminder_groups/1.json&email=john@gmail.com&token=QswTqzRAXbudR9szoZ5K}}}

Example response:

{{{
{
  "id": 1,
  "name": "Reminder group name",
  "addresses": ["85512345678","85512345679"],
  "project_id": 1,
  "created_at": "2013-04-4T02:28:56Z",
  "updated_at": "2013-04-24T02:28:56Z"
}
}}}

== Delete a reminder group ==

{{{HTTP DELETE /api2/reminder_groups/<id>.json?email=<email>&token=<auth_token>}}}

Example request:

{{{HTTP DELETE /api2/reminder_groups/1.json?email=john@gmail.com&token=QswTqzRAXbudR9szoZ5K}}}

Example response:

{{{
{
  "id": 1,
  "name": "Reminder group name",
  "addresses": ["85512345678","85512345679"],
  "project_id": 1,
  "created_at": "2013-04-4T02:28:56Z",
  "updated_at": "2013-04-24T02:28:56Z"
}
}}}
