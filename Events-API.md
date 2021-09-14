The following events can be enabled via the eventsQ (and SL eventsQ server).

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
	 unixtime: EventHappened@unixtime,
	 UID: rental UID
}
``` 
these are all the fields that could be in a event, 
please note depending on the event some fields maybe missing.

Example script
----
```
string getValueOrDefault(string json,string index,string defaultValue)
{
    string type = llJsonValueType(json,[index]);
    if (type == JSON_INVALID) {
        return defaultValue;
    }
    return (string)llJsonGetValue(json,[index]);
}
default
{
    link_message(integer sender,integer channel,string eventMessage,key eventName)
    {
        if(channel == 123)
        {
            // events channel
            string package = getValueOrDefault(eventMessage,"package","No package");
            string port = getValueOrDefault(eventMessage,"port","No port");
            string server = getValueOrDefault(eventMessage,"server","No server");
            string uuid = getValueOrDefault(eventMessage,"uuid","No uuid");
            string name = getValueOrDefault(eventMessage,"name","No name");
            string unixtime = getValueOrDefault(eventMessage,"unixtime","No unixtime");
            string uid = getValueOrDefault(eventMessage,"uid","No uid");
            list bits = [package,port,server,uuid,name,unixtime,uid];
            llOwnerSay("Event: "+(string)eventName+" = "+llList2CSV(bits));
        }
    }
}

```
save as a new script and add to the server along with: sa7.eventq.[Version]

example output of test script
```
[06:13] Object: Event: RentalExpire = UnitTestPackage, 9004, Testing, 
499c3e36-69b3-40e5-9229-0cfa5db30766, Test Buyer, 1631589124, d6591784
```

