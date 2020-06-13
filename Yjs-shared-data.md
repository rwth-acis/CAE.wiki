The Community Application Editor uses [Yjs](http://y-js.org/) for the realization of the shared modeling editor.

The content shared via Yjs should be documented here. Note, that the documentation is not complete yet.

# Overview
Note, for anonymous users there does not exist a sub. There's a different identifier used there.

| Variable | Type  | Content Description                                                                                                                                                   |
|----------|-------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| data     | Map   | contains metamodel and model                                                                                                                                          |
| users    | Map   | Maps Yjs client id to sub of logged in user.                                                                                                                          |
| userList | Map   | Maps users sub to object containing more information on the user, e.g. name and email.                                                                                |
| join     | Map   |                                                                                                                                                                       |
| undo     | Array |                                                                                                                                                                       |
| redo     | Array |                                                                                                                                                                       |
| canvas   | Map   |                                                                                                                                                                       |
| nodes    | Map   |                                                                                                                                                                       |
| edges    | Map   |                                                                                                                                                                       |
| select   | Map   |                                                                                                                                                                       |
| views    | Map   |                                                                                                                                                                       |
| text     | Text  |                                                                                                                                                                       |

# Detailed description

## data
The data map contains the keys "metamodel" and "model" and stores the (meta)model which gets used in the modeling space.

## users
When a user enters the modeling space, then the activity widget (or the Canvas) from SyncMeta adds an entry to the users map.
This entry uses y.db.userId (which is the user id of the Yjs client) as the key.
The value gets set to the sub of the user which got received from Learning Layers.

## userList
The userList may be used to get more detailed information on users. When just having there sub, the userList allows to get more information such as the full name or email of a user.

## join
