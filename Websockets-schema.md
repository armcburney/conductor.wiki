## Raw websockets

```
receive (1) ["client_connected",{"connection_id":"24bf41aa-0554-4966-bb01-c02c99ac9af1"},{"id":null,"channel":null,"user_id":null,"success":null,"result":null,"token":null,"server_token":null}]
send    (2) ["worker.connect",{"key":"8a061e3f56da3ada68e397862a88cca899d926ab5f87d092ff0e304e7ebe582a"},{"id":128540}]
receive (3) ["worker.connect",null,{"id":128540,"channel":null,"user_id":null,"success":true,"result":null,"token":null,"server_token":null}]
receive (4) ["worker.registered",{"id":10},{"id":null,"channel":null,"user_id":null,"success":null,"result":null,"token":null,"server_token":null}]
receive (5) ["websocket_rails.channel_token",{"token":"feb109b8-c71b-4b1a-90c1-d67fe0badf55"},{"id":null,"channel":"worker.10","user_id":null,"success":null,"result":null,"token":null,"server_token":null}]
receive (6) ["worker.spawn",{"id":2,"script":"yes abhishek","working_directory":"~","environment_variables":"","timeout":null,"name":"Yes Abhishek","user_id":1,"created_at":"2017-10-04T20:42:14.689Z","updated_at":"2017-10-04T20:42:14.689Z"},{"id":null,"channel":"worker.10","user_id":null,"success":null,"result":null,"token":"feb109b8-c71b-4b1a-90c1-d67fe0badf55","server_token":null}]
```

### Meaning
1. Initial connection confirmation from websocket-rails
2. Request to connect with an API key. If you already have an id, add the `id` field into the object with the `key` field.
3. Confirmation of a successful connect (`success` will be false if, for example, there is an API key mismatch)
4. Message letting you know what your `id` is so that you can reconnect with it later (this will be sent even after connecting with an existing `id`, for consistency.)
5. Internal websocket-rails message confirming subscription to spawn events (you can safely ignore this)
8. Incoming spawn request

### Additional info
If you send an additional element in the request array that looks like `{id: 1234}`, a success/failure response will include this id so that you can keep track of which it was responding to. This isn't useful right now, but maybe will be later.

## Job Info Schema
WebSocket messages used to convey info about running jobs.

`send   (100) ["job.stdout", {id: 123, key: "...", stdout: "abhishek"}]`<br>
Send a line of program stdout to the server. An empty 'stdout' field in the struct means EOF.

`send   (101) ["job.stderr", {id: 123, key: "...", stderr: "abhishek"}]`<br>
Send a line of program stderr to the server. An empty 'stderr' field in the struct means EOF.

`send   (102) ["job.return_code", {id: 123, key: "...", return_code: -1}]`<br>
On job termination, the return code.

## Js console testing
```js
dispatcher.bind("worker.registered", data=>dispatcher.subscribe("worker."+data.id).bind("worker.spawn", data=>console.log(data)));
dispatcher.trigger("worker.connect", {key: "8a061e3f56da3ada68e397862a88cca899d926ab5f87d092ff0e304e7ebe582a"}, ()=>console.log("s"), ()=>console.log("e"));
```