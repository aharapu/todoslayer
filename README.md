# To Do Slayer

This is a placeholder readme for an app not yet implemented.

### Technical guidelines
The plan is a local-first to-do app with a focus on performance. It should feel instant on any device and require no network connection.
An optional connection with a subscription would provide the ability to sync data. All sync operations must be asyncronous, with the app performing
at its local maxium speed at all times.
In order to have strong auditing as well as the ability to reconcile conflicting changes made across devices, the architectural style
of event sourcing is to be employed.

### Application design
In terms of functionality, tasks shall have different types of configurations, enabling some tasks to be recursive by different patterns,
the most important market differentiator being the "revive task after specific duration".

### Technical design constraints
In the webb app variant, it is important for the user to have proper awareness of how and where the data is stored. Before first entering the app
a choice must be made on how the app should store the data. Today, there are browser-specific APIs that allow apps to use integrated sqlite databases.

### Local development
The local development environment must have a single script that, when run, all the necessary setup is fully automated.

