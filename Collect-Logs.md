Following the steps to collect logs in an external USB drive:

- attach a USB pen drive with a ODA folder in its root (make sure to have an ODA folder inside the drive, create it)
- set the correct usb path in advanced settings of ODA app
- set verbose/debug log level
- enable external log
- run the app until the issue/crash
- if everything is done correctly you should find one or more files in ODA folder of USB drive, send them to me in a private message

Some considerations:
- Don't enable log protocol, it will slow down the app and it's not necessary.
- In verbose level the app will log many many information, so it's not the case to keep this level for long travel
- At the end disabile external log and set log level at INFO from same settings.