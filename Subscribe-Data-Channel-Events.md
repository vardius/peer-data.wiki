```javascript
import PeerData, {EventType} from 'peer-data';

let peerData = new PeerData();

peerData.on(EventType.OPEN, () => console.log('New peer connected'));
peerData.on(EventType.CLOSE, () => console.log('Peer disconected'));
peerData.on(EventType.DATA, event => console.log(event));
peerData.on(EventType.ERROR, event => console.log(event));
peerData.on(EventType.LOG, event => console.log(event));
```