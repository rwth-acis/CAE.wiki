The Community Application Editor uses [Yjs](http://y-js.org/) for the realization of the shared modeling editor.

The content shared via Yjs should be documented here. Note, that the documentation is not complete yet.

# Overview

| Variable       | Type  | Content Description                                                                                                                     |
|----------------|-------|-----------------------------------------------------------------------------------------------------------------------------------------|
| data           | Map   | Contains metamodel, model, wireframe and metadataDoc.                                                                                                |
| users          | Map   | Maps Yjs client id to sub of logged in user.                                                                                            |
| userList       | Map   | Maps users sub to object containing more information on the user, e.g. name and email.                                                  |
| join           | Map   | Used for join and leave events of users.                                                                                                |
| undo           | Array |                                                                                                                                         |
| redo           | Array |                                                                                                                                         |
| canvas         | Map   |                                                                                                                                         |
| nodes          | Map   |                                                                                                                                         |
| edges          | Map   |                                                                                                                                         |
| select         | Map   |                                                                                                                                         |
| views          | Map   |                                                                                                                                         |
| text           | Text  |                                                                                                                                         |
| widgetConfig   | Map   | Currently only used to enable/disable view only mode of the SyncMeta widgets.                                                           |

# Detailed description

## data

The data map contains the keys "metamodel", "model", "wireframe" and "metadataDoc".
The value stored with key "metadataDoc" has the following structure

```json
{
    "componentId": componentId,
    "docType": "json",
    "docString": "",
    "docInput": infoNode
}
```

and gets stored by the Swagger Widget.

## users

When a user enters the modeling space, then the activity widget (or the Canvas) from SyncMeta adds an entry to the users map.
This entry uses y.db.userId (which is the user id of the Yjs client) as the key.
The value gets set to the sub of the user which got received from Learning Layers.

## userList

The userList may be used to get more detailed information on users. When just having there sub, the userList allows to get more information such as the full name or email of a user.

## join

The join-map is used to handle joining and leaving of users. If a user joins the modeling space, then a join message gets sent. This notifies the other users, that someone joined the modeling. Every user who receives this join message, also sends a join message back to all the other users. Since that, a new user will receive join events from every user too and can use these to find out which users are currently online.

## undo

## redo

## canvas

## nodes

## edges

## select

## views

## text

## widgetConfig

This map currently only contains the key "view_only". If this is set to true, then the SyncMeta widgets should not have their editing functionalities enabled. Note, this shared map is currently only supported in the development version of the CAE.
