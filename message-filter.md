[id="message-filter",reftext="Message Filter"]
===== Message Filter
[cols="<25%h,<75%"]
|===========================================
|Icon|image:images/icons/metl-filter-48x48-color.png[]
|Use When|Messages containing a specific header or parameter are not desired in the rest of the flow.
|Samples|
|Description|The message filter component allows you to filter out an entire message based on header and/or flow parameters via an expression.   
|Inbound Message Type|Any Message Type
|Output Message Type|Any Message Type
|===========================================

====== Properties

[options="header" cols="<25%,<75%"]
|===========================================
|Name|Description
|link:input-model[Input Model]|
|link:enabled[Enabled]|
|Message Type to Filter|Selection of either CONTENT or CONTROL
|Filter Expression|The expression to be evaluated against header and/or flow parameters to check for match
|link:log-input[Log Input]|
|link:log-output[Log Output]|
|link:inbound-queue-capacity[Inbound Queue Capacity]|

|===========================================
