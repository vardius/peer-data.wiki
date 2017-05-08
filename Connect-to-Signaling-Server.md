`PeerData` needs signaling server to work.
Before `connect` you need to set signaling server.
You can use default signaling server.

```javascript
import PeerData, {SocketChannel} from 'peer-data';

let signaling = new SocketChannel();
let peerData = new PeerData();

peerData.signaling = signaling;
peerData.connect();
```

[PeerDataServer](https://github.com/Vardius/peer-data-server) example of socket.io signaling server implementation for `SocketChannel`. 