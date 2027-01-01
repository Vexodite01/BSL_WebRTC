# Frontend handoff (public/index.html)

The old index.html will NOT work with the new server. Signaling is at `wss://<host>/signal`.

## Server to client
| Message | What to do |
|---|---|
| `{"type":"welcome","id":0,"peers":[...]}` | Save your id. Create a connection and send an **offer** to every id in `peers`. |
| `{"type":"peer-joined","peerId":3}` | Wait. The newcomer sends you the offer. |
| `{"type":"peer-left","peerId":3}` | Close that connection and remove its video tile. |
| `full` (plain text) | Room already has 5 people. |
| `invalid-path` (plain text) | Wrong WebSocket URL. |

Check for the two plain-text messages before calling `JSON.parse`.

## Client to server
Always include `to`. The server adds `from` and forwards it.

    {"type":"offer","to":3,"description":{...}}
    {"type":"answer","to":3,"description":{...}}
    {"type":"candidate","to":3,"candidate":{...}}

## Notes
- Keep one RTCPeerConnection and one ICE candidate queue per peer id.
- Ids are 0 to 4 and get reused, and 0 is a valid id (don't use `if (id)`).
- Required by the lab: video grid, status (`#status`), participant counter, `#videos`,
  `#join`, `#leave`, mic and camera toggles, full redesign.
