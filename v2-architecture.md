# Entities and event relationships

Following are the main entities involved in Markdown notes and below them are the list of events that cause them to update.

| Notebook              | Notes            | Status bar            |
|-----------------------|------------------|-----------------------|
| Note added            | Notebook changed | Notebook changed      |
| Note deleted          | Notebook deleted | Notebook deleted      |
| Note completed        | Notebook added   | Date changed          |
| Hours added / changed | Date changed     | Note added            |
| Date changed          |                  | Note deleted          |
|                       |                  | Note completed        |
|                       |                  | Hours added / changed |
|                       |                  | Date changed          |

## Design patterns

I'm planning to use a variation of the observer pattern to handle the events between the various entities.
```
                                                     +---------------+
+--------------+                                     |               |
|              |                                     |   Notebook    |
|    Notes     |                                     |               |
|              |                                     +-------+-------+
+--------------+                                             |
               |              +--------------+               |
               |              |              |               |
               +-------------->  Mediator    <---------------+
                              |              |
                              +-------^------+
                                      |
                                      |
     +----------------+               |
     |                |               |
     |  Status bar    +---------------+
     |                |
     +----------------+

```
The mediator will receive all the events and then pass them onto the appropriate subscribers for that event.

Lets take an example - User updates a note and marks it completed, in which case the following has to be done,

1. Number of completed notes in the notebook should change.
2. Number of completed notes in the status bar should change.

Whenever a user marks a note as done, the note module will publish on the mediator. The status bar and notebooks are subscribed to this event, and will be updated with this new information.
