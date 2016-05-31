= Verboice API =

== Libraries ==

There are some libraries for accessing this API in several languages:
  * Ruby: [[https://bitbucket.org/instedd/verboice-api-ruby]]
  * R: [[https://bitbucket.org/instedd/rverboice]]

== Authentication ==

Authentication is always [[http://en.wikipedia.org/wiki/Basic_access_authentication|Basic HTTP Auth]] with the account email as the username and the account password as the password.

== Enqueue Call ==

This action enqueues a call in Verboice.

{{{HTTP GET /api/call?channel=<channel>&address=<address>}}}

or

{{{HTTP POST /api/call}}}

==== Required parameters ====

  * **channel**: the name of the channel in which to enqueue the call
  * **address**: the phone number or sip address to call

==== Specifying a call flow to execute ====

These are the different ways to specify a call flow to execute:

  * Specify a **call_flow_id** parameter with the id of a call flow
  * Speficy a **call_flow** parameter with the name of a call flow
  * Speficy the flow in the POST data as, for example, a [[http://www.twilio.com/docs/api/twiml|TwiML]]. In this case the project will be the one associated to the channel specified with the **channel** parameter, or can be overwritten by specifying a **project_id** parameter with the id of a project.

==== Specifying call variables ====

These can be specified with query parameters. For example, to define an "age" variable with value 38, you can do:

{{{HTTP GET /api/call?channel=<channel>&address=<address>&vars[age]=38}}}

==== Optional time-related parameters ====

  * **schedule_id** or **schedule** to specify the schedule to use with and id or name, respectively
  * **not_before** to specify that the call must not be issued before a date (for example: '2012-01-02 10:11:12')
  * **not_after** to specify that the call must not be issued after a date (for example: '2012-01-02 10:11:12')
  * **time_zone** to specify a time zone for the previous parameter (for example: 'Buenos Aires')

== Get all contacts in a project ==

{{{HTTP GET /api/projects/<project_id>/contacts.json}}}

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

{{{HTTP GET /api/projects/<project_id>/contacts/by_address/<address>.json}}}

Example request:

{{{HTTP GET /api/projects/<project_id>/contacts/by_address/1543949458.json}}}

Example response:

{{{
{
  id: 1,
  addresses: ["1543949458", "1543949459"],
  vars: {age: 38, "favorite color": "blue"}
}
}}}

== Update a contact's variable in a project given an address ==

{{{HTTP PUT /api/projects/<project_id>/contacts/by_address/<address>.json?vars[var_name]=var_value}}}

The PUT body must be empty, but must still be specified (with length 0). The response is the updated contact, as a JSON.

Example request:

{{{HTTP PUT /api/projects/<project_id>/contacts/by_address/1543949458.json?vars[age]=39}}}

Example response:

{{{
{
  id: 1,
  addresses: ["1543949458", "1543949459"],
  vars: {age: 39, "favorite color": "blue"}
}
}}}

== Update all contacts' variables in a project given an address ==

{{{HTTP PUT /api/projects/<project_id>/contacts/all.json?vars[var_name]=var_value}}}

The PUT body must be empty, but must still be specified (with length 0). The response is the updated contacts, as a JSON.

Example request:

{{{HTTP PUT /api/projects/<project_id>/contacts/all.json?vars[age]=39}}}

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

{{{HTTP POST /api/projects/<project_id>}/contacts.json}}}

Example request:

{{{HTTP POST /api/projects/<project_id>/contacts.json?addresses[]=85512345678&addreses[]=85511555666}}}

Example response:

{{{
{
  "success": ["85512345678"],
  "existing": ["85511555666"],
  "project_id": 1
}
}}}

== Deregister contacts ==

{{{HTTP DELETE /api/projects/<project_id>}/contacts/unregistration.json}}}

Example request:

{{{HTTP DELETE /api/projects/<project_id>}/contacts/unregistration.json?addresses[]=85512345678&addreses[]=85512345679}}}

Example response:

{{{
{
  "success": ["85512345678"],
  "non-existing": ["85512345679"],
  "project_id": 1
}
}}}

== List all reminder groups ==

{{{HTTP GET /api/projects/<project_id>/reminder_groups.json}}}

Example request:

{{{HTTP GET /api/projects/<project_id>/reminder_groups.json}}}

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

{{{HTTP POST /api/projects/<project_id>/reminder_groups.json}}}

Example request:

{{{HTTP POST /api/projects/<project_id>/reminder_groups.json}}}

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

== Update a reminder group ==

{{{HTTP PUT /api/reminder_groups/<id>.json}}}

Example request:

{{{HTTP PUT /api/reminder_groups/1.json}}}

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


== Register a contact to reminder group ==

{{{HTTP POST /api/reminder_groups/<id>/contacts.json}}}

==== Request parameter ====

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

{{{HTTP PUT /api/reminder_groups/<id>.json}}}

Example request:

{{{HTTP PUT /api/reminder_groups/1.json}}}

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

{{{HTTP DELETE /api/reminder_groups/<id>.json}}}

Example request:

{{{HTTP DELETE /api/reminder_groups/1.json}}}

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
