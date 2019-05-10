## [The signaling server](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Signaling_and_video_calling#The_signaling_server)
Signaling is the process of coordinating communication. In order for a WebRTC application to set up a 'call', its clients need to exchange information:

- Session control messages used to open or close communication.
- Error messages.
- Key data, used to establish secure connections.
- Network data, such as a host's IP address and port as seen by the outside world.

`PeerData` needs signaling server to work. Before `connect` you need to set signaling server. You can use ready to go Socket Channel included in `peer-data` package.

```javascript
import PeerData, {SocketChannel} from 'peer-data';

let peerData = new PeerData();
let signaling = new SocketChannel('http://localhost:8080');

peerData.connect();
```

[PeerDataServer](https://github.com/Vardius/peer-data-server) example of socket.io signaling server implementation for `SocketChannel`. 

If you want to create custom signaling channel, take a look what events does dispatch and subscribe to [socket-channel.ts](https://github.com/vardius/peer-data/blob/master/src/app/signaling/socket-channel.ts) and remember to do the same.