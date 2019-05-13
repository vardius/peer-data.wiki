Error handling example:
```typescript
import PeerData from 'peer-data';

const servers = {
  iceServers: [
    {url: "stun:stun.1.google.com:19302"}
  ]
};

const peerData = new PeerData(servers);
const room = peerData.connect('test-room');

//return promise witch when resolved will return participant object
//you can catch errors here to know if the peer connection init failed
room
    .on("participant", participant => {
      //here you can catch errors for ice candidates negotiation
      //and setting remote description (only for getting an answer)
      //remote description errors provided by offer are thrown by promise
      participant.on("error", event => {
        console.log("error", event);

        // You can renegotiate connection with peer by calling
        participant.renegotiate();
    })
    // catch room connection errors
    .on("error", event => console.log(event));
});
```