[id="binary-file-reader",reftext="Binary File Reader"]
===== Binary File Reader
[cols="<25%h,<75%"]
|===========================================
|Icon|image:images/icons/metl-binary-reader-48x48-color.png[]
|Use When|Data needs read from a binary file
|Samples|
|Description|The Binary File Reader is used to read data from one or more binary based files.

The Binary File Reader can read one or more files and pass the data read to downstream components.
The file name(s) and path(s) of the file(s) to be read can be specified in the File Path parameter
below, or can be specified in the payload of the inbound message.

|Inbound Message Type|Binary Based Message
|Output Message Type|Binary Based Message
|===========================================

====== Parameters

[options="header" cols="<25%,<75%"]
|===========================================
|Name|Description
|Resource|The file based resource (either local or remote) on which the file to be read resides.
|link:enabled[Enabled]|
|link:run-when[Run When]|
|Get File Name From Message|If selected, the path and file name to be read will be determined by the payload of the
incoming message.  This option is used frequently with the File Poller component.  If this setting is not selected,
the path and file to be read is based on the File Path property below.
|Must Exist|Whether the file must exist
|File Path|The relative path and file of the file to be read.  The relative path and file are concatenated with the 
absolute path specified in the File based resource.
|link:action-on-success[Action On Success]|
|link:archive-on-success-path[Archive On Success Path]|
|link:action-on-error[Action On Error]|
|link:archive-on-error-path[Archive On Error Path]|
|Size / Message (MB)|TODO: implement if the file is bigger than the allowable message size
|Send Control Message on EOF|Whether to send a control message at EOF for each file read
|link:log-input[Log Input]|
|link:log-output[Log Output]|
|link:inbound-queue-capacity[Inbound Queue Capacity]|
|link:Shared[Shared]|
|===========================================
