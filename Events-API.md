The following events can be enabled via the eventsQ (and SL eventsQ server)


Events
===

Event Name | Event Message | Triggered on  |  Requires version
RentalStart | ```{packagename: X, port: X, server: X, uuid: avatarUUID, name: avatarName }``` | A user renting a stream (even if they have a stream) |  1.0.2.1
RentalEnd   | ```{packagename: X, port: X, server: X, uuid: avatarUUID, name: avatarName }``` | a rental being revoked by the admin panel | 1.0.2.1
RentalExpire | ```{packagename: X, port: X, server: X, uuid: avatarUUID, name: avatarName }``` | a rental switching to the expired notice level | 1.0.2.1
RentalRenew | ```{packagename: X, port: X, server: X, uuid: avatarUUID, name: avatarName }``` | a rental that was expired switching to any other state | 1.0.2.1

