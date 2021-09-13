
The following events can be enabled via the eventsQ (and SL eventsQ server)


Events
----
| Event Name | Event Message | Triggered on |  Requires version |
|--|--|--|--|
| RentalStart  | JsonObject | Renting a stream (even if they have a stream) |  1.0.2.2 |
| RentalEnd | JsonObject | Rental revoked |  1.0.2.2 |
| RentalExpire | JsonObject | Expired notice level [via notice server] |  1.0.2.2 |
| RentalRenew | JsonObject | Leaving expired notice level [via renew only] |  1.0.2.2 |


Json Object
----
 ```
 {
	 packagename: Full package name, 
	 port: Assigned port number, 
	 server: ServerIP, 
	 uuid: avatar UUID, 
	 name: avatar Name,
	 unixtime: EventHappened@unixtime 
}
``` 
this is the default event message that is created

Example script
----
```
lsl here
```

