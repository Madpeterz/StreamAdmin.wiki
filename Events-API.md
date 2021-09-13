
The following events can be enabled via the eventsQ (and SL eventsQ server)


Events
----
| Event Name | Triggered on |  Requires version |
|--|--|--|
| RentalStart  | Renting a stream (even if they have a stream) |  1.0.2.2 |
| RentalEnd | Rental revoked |  1.0.2.2 |
| RentalExpire | Expired notice level [via notice server] |  1.0.2.2 |
| RentalRenew | Leaving expired notice level [via renew only] |  1.0.2.2 |


Json Object
----
 ```
 {
	 package: Full package name, 
	 port: Assigned port number, 
	 server: ServerIP, 
	 uuid: avatar UUID, 
	 name: avatar Name,
	 unixtime: EventHappened@unixtime
         UID: rental UID
}
``` 
these are all the fields that could be in a event, 
please note depending on the event some fields maybe missing.

Example script
----
```
lsl here
```

