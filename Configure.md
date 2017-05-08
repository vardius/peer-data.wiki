## Configure PeerData client

### Set connection configuration
```javascript
import PeerData from 'peer-data';

let servers = {
  iceServers: [
    {url: "stun:stun.1.google.com:19302"}
  ]
};
let peerData = new PeerData(servers);
```

Or after initialization

```javascript
import PeerData from 'peer-data';

let servers = {
  iceServers: [
    {url: "stun:stun.1.google.com:19302"}
  ]
};
let peerData = new PeerData();
peerData.servers = servers;
```

### Set data channels configuration
```javascript
import PeerData from 'peer-data';

let constraints = {ordered: true};
let peerData = new PeerData({}, constraints);
```

Or after initialization

```javascript
import PeerData from 'peer-data';

let constraints = {ordered: true};
let peerData = new PeerData();
peerData.dataConstraints = constraints;
```