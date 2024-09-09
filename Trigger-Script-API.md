The CareRight trigger script system allows workflows to be attached to various objects in the system.  These scripts are written in Javascript and are *triggered* by specific events in the system.

Trigger scripts are attached to *triggerable classes*.  These classes represent objects in the system and may be of one of 4 types:
* Patient
* Admission
* Episode
* Other

Browse the [Generated Documentation](https://careright.github.io/trigger-classes/doc/).

## Script execution environment

Trigger scripts run in the context of a triggerable class instance.  These class instances will have various functions available to them and each class will have its methods described below.  The script execution environment also provides some built in function to aid in development and debugging of your scripts.

* `alert(message)`
  Display the given message to the user in an alert box

* `console.info(message)`
  Display the given message as an info level message in the javascript console

* `console.warn(message)`
  Display the given message as a warning level message in the javascript console

* `console.error(message)`
  Display the given message as an error level message in the javascript console

* `console.debug(message)`
  Display the given message as a debug level message in the javascript console

* `current_user`
  The `User` who caused the trigger script to fire

* `redirect(location, message)`
  Redirect the browser to the given location and optionally display the given message as a notice.
  The _location_ may be a string with the desired URL or a script object in which case the system will redirect to the page described by the object.
For example:
```javascript
redirect(this.patient)
```
