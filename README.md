# BSL_WebRTC

Multi-participant (up to 5) WebRTC video call using BSL v1.3.4. No login required.

## Group Members
| Name | GitHub | Contribution |
|---|---|---|
| | | Signaling server, security setup, documentation |
| | | Frontend client and UI redesign |

## Setup
```bash
bonezegei --version   # must show v1.3.4
bzg install

# generate a local certificate (use Git Bash on Windows)
mkdir -p cert
openssl req -x509 -newkey rsa:4096 -keyout cert/key.pem -out cert/cert.pem -sha256 -days 365 -nodes -subj "/CN=localhost"

bzg run               # Linux/macOS: sudo bzg run (port 443)
```
Open https://localhost and accept the self-signed certificate warning.

## WebSocket Signaling (app.bzg)
The server keeps 5 slots and rejects a 6th client with `full`:
```js
var peers = [-1, -1, -1, -1, -1];
```
A newcomer receives the existing ids (`welcome`), and the others receive `peer-joined`.
Offers, answers and ICE candidates go only to the member in `to`:
```js
data.from = clientId; // set by server so it can't be faked
server.send(target, stringifyJSON(data));
```
On disconnect, the slot is freed and the others receive `peer-left`.

## WebRTC Client and UI Redesign
_To be written by the frontend member._

## Terminal Logs
_Paste the output of `bonezegei --version`, `bzg install` and `bzg run`._

## Screenshots
_Add screenshots of the live call._
