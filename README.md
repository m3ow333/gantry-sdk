<div align="center">

<img src="banner.svg" width="100%" alt="Gantry SDK. Program your control room. An animated multiview cuts between five cameras while the red tally light follows.">

<br><br>

![Status](https://img.shields.io/badge/status-coming_soon-F2541F?style=flat-square&labelColor=14161A)
![TypeScript](https://img.shields.io/badge/TypeScript-Node_%26_browser-F4F4F1?style=flat-square&labelColor=14161A)
![Swift](https://img.shields.io/badge/Swift-macOS_%26_iOS-F4F4F1?style=flat-square&labelColor=14161A)
![SDK](https://img.shields.io/badge/SDK-open_to_everyone-29BD59?style=flat-square&labelColor=14161A)
![Gantry app](https://img.shields.io/badge/Gantry_app-licence_required-ED2924?style=flat-square&labelColor=14161A)

**[First cut](#first-cut)** &nbsp;·&nbsp; **[Recipes](#recipes)** &nbsp;·&nbsp; **[API](#the-api)** &nbsp;·&nbsp; **[Swift](#swift)** &nbsp;·&nbsp; **[Any language](#any-other-language)** &nbsp;·&nbsp; **[Licensing](#licensing)**

</div>

<br>

Gantry is a live video switcher for the Mac. It takes in iPhones, USB cameras, capture cards, PTZ and network cameras, then mixes, records and streams them.

**The SDK lets your code sit in the operator's chair.** Cut cameras from a webhook. Turn on a real lamp when someone goes on air. Start the recording when the meeting starts. Build the control panel you always wanted.

```ts
import { connect } from "@gantry/sdk";

const gantry = await connect({ host: "studio.local", key: process.env.GANTRY_KEY });

await gantry.preview("close-up");
await gantry.take("mix", { seconds: 0.8 });   // you're on air
```

> [!NOTE]
> **The SDK is not out yet.** This page shows the API we are building, and details may change before 1.0. Watch this repository (**Watch → Custom → Releases**) to hear about the first release.

<br>

## First cut

**1. Open Gantry** on your Mac, with an active licence.

**2. Create a key** in Gantry under **Settings → SDK**. Each key can be revoked on its own.

**3. Connect** from any machine on the same network and see what's there:

```ts
const gantry = await connect({ host: "studio.local", key: process.env.GANTRY_KEY });

for (const input of gantry.inputs) {
  console.log(input.id, input.kind, input.state);
}
// wide      usb    live
// close-up  phone  live
// stage     rtsp   connecting
```

**4. Cut.**

```ts
await gantry.cut("wide");
```

<br>

## How it fits together

```mermaid
flowchart LR
  subgraph you["Your code"]
    A["Script, bot, panel,<br>Stream Deck, web app"] --> B["Gantry SDK"]
  end
  subgraph mac["Your Mac"]
    C["Gantry app"]
  end
  D["Cameras"] --> C
  B <-->|"commands and events<br>over your network"| C
  C --> E["Program"]
  C --> F["Recordings"]
  C --> G["Streams"]
```

The SDK is a remote control. Video stays inside Gantry, so your code can be slow, restart or crash, and **the show stays on air**.

<br>

## Recipes

### Light a real lamp when a camera is live

```ts
gantry.on("tally", ({ input, state }) => {
  if (input === "wide") lamp.set(state === "program" ? "red" : "off");
});
```

### Let the conversation pick the camera

```ts
const seats = { anna: "cam-1", marco: "cam-2" };

transcriber.on("speaker", async (name) => {
  const next = seats[name];
  if (next && next !== gantry.program) await gantry.cut(next);
});
```

### Record every camera and mark the good bits

```ts
const take = await gantry.record.start({ name: "Episode 12", iso: true });

button.on("press", () => take.mark("Great answer"));

const { folder } = await take.stop();
```

You get a folder that is ready for the edit:

```text
2027-01-14 19.30.00 Episode 12/
├── Wide.mov              each camera on its own,
├── Close up.mov          all with the same timecode
├── Program.mov           what the audience saw
├── Live cut.edl          your cuts and markers
└── Live cut.fcpxml       your cuts, for Final Cut Pro
```

### Put a guest next to the host

```ts
await gantry.scenes.save("interview", {
  layout: "two",                    // pip · two · split · three · four
  inputs: ["host", "guest"],
  background: "#0D0F14",
});

await gantry.preview("interview");  // a scene works just like a camera
await gantry.take("push");
```

### Go live, and know when it wobbles

```ts
await gantry.stream.start("main");

gantry.on("stream", ({ health, reason }) => {
  if (health === "waiting") alertCrew(`Stream is reconnecting: ${reason}`);
});
```

<br>

## The API

### Switching

| Call | What it does |
| :--- | :--- |
| `gantry.cut(id)` | Puts an input or scene on air immediately |
| `gantry.preview(id)` | Lines it up as next |
| `gantry.take(transition?, { seconds })` | Moves preview to program |
| `gantry.tbar(0…1)` | Drives the transition by hand, for a real fader |
| `gantry.fadeToBlack(on)` | Fades the program out or back in |

**Transitions:** `mix` `dip` `wipe` `wipeDown` `circle` `push` `slide` `zoom` `stinger`

### Inputs

| Call | What it does |
| :--- | :--- |
| `gantry.inputs` | Every input with its kind, state and live stats |
| `gantry.input(id).look({ … })` | Exposure, contrast, saturation, temperature, tint, crop, rotation |
| `gantry.input(id).key({ color })` | Green screen, with tolerance, softness and spill |
| `gantry.input(id).delay(ms)` | Lines up a camera that runs early |

**Kinds:** `phone` `usb` `rtsp` `rtmp` `url` `clip` `still` `test`

### Recording, streaming, time

| Call | What it does |
| :--- | :--- |
| `gantry.record.start({ name, iso })` | Records the program, and each camera if `iso` is on |
| `gantry.stream.start(id)` · `stop(id)` | Controls a stream that is set up in Gantry |
| `gantry.timecode` | House timecode, from 23.976 to 60 fps, with drop-frame |

### Events

```ts
gantry.on("tally",  ({ input, state }) => {});         // program · preview · off
gantry.on("cut",    ({ from, to, timecode }) => {});
gantry.on("input",  ({ id, state, stats }) => {});     // connecting · live · lost · failed
gantry.on("record", ({ state, folder }) => {});
gantry.on("stream", ({ id, health, reason }) => {});
```

The connection restores itself, then sends the current state again, so a tally light never stays stuck on.

### Errors

Errors say what went wrong in words you can show to a person.

```ts
try {
  await gantry.cut("balcony");
} catch (error) {
  error.code;      // "unknown_input"
  error.message;   // "There is no input called balcony"
}
```

<br>

## Swift

The same API, for Mac, iPhone and iPad apps.

```swift
import GantrySDK

let gantry = try await Gantry.connect(host: "studio.local", key: key)

try await gantry.preview("close-up")
try await gantry.take(.mix, seconds: 0.8)

for await tally in gantry.tally where tally.state == .program {
    print("\(tally.input) is on air")
}
```

<br>

## Any other language

Underneath, it's JSON over one WebSocket. If your language can open a socket, it can run a show.

```jsonc
// you send
{ "id": 1, "do": "take", "with": "mix", "seconds": 0.8 }

// Gantry answers
{ "id": 1, "ok": true, "timecode": "19:42:07;12" }

// and tells everyone
{ "event": "tally", "input": "close-up", "state": "program" }
```

<br>

## Licensing

**The SDK is open to everyone. The Gantry app needs a licence.**

| | Gantry SDK | Gantry app |
| :--- | :--- | :--- |
| **What it is** | The code in this repository | The switcher that runs on your Mac |
| **Who can use it** | Everyone, free of charge | Licence holders |
| **What you need** | Nothing, just build | A licence for Gantry |

If you share something built with the SDK, the people using it need their own licensed copy of Gantry to connect to. The SDK does not contain the app or unlock it.

The SDK is released under the [Apache License 2.0](LICENSE). The Gantry app is a separate product with its own licence.

<br>

## Keys and safety

- Every connection needs a key. Treat it like a password: anyone who has it can change what's on air.
- Keep keys in an environment variable, never in your repository.
- Gantry is made for your local network. Don't open its port to the internet.

<br>

## Help shape it

The API isn't final, so this is the best time to change it. Open an issue and tell us what you want to build, which call is missing, or which name confused you.

<br>

<div align="center">

**Standby. And… take.**

<sub>Banner photos by [Yvette de Wit](https://stocksnap.io/photo/people-party-AWAFB2ZLMS), [Suvan Chowdhury](https://stocksnap.io/photo/electric-guitar-45VQJS6717), [Vidsplay](https://stocksnap.io/photo/microphone-drums-N06ELOLAT9), [Marcin Milewski](https://stocksnap.io/photo/dj-mixer-5WFFFULB4G) and [Desi Mendoza](https://stocksnap.io/photo/band-singer-2BE6B9D920), released under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).</sub>

</div>
