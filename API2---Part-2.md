= Verboice API2 =

<<toc>>

== Libraries ==

There are some libraries for accessing this API in several languages:
  * Ruby: [[https://bitbucket.org/instedd/verboice-api-ruby]]
  * R: [[https://bitbucket.org/instedd/rverboice]]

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
