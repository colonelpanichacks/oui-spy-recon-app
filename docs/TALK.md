[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

<a id="talk"></a>

# Talk and chat

Your boards carry voice and messages over the same mesh, with no router, no internet and no phone network.

## Push to talk

**Talk** is a walkie-talkie for the fleet. Hold to talk on the Recon (its button and microphone) or in the app (your phone's or your computer's microphone), and the fleet hears it: a Recon on its speaker, the app on yours. One talks at a time, and everyone sees who has the floor.

- **Wideband from the app.** The app's microphone goes as Opus at 16 kHz to a board whose firmware came with the app 0.2.272 or later, and as 8 kHz voice to an older one. A Recon's own microphone sends 8 kHz voice, which the app plays at 16 kHz.
- **Update every app.** An app before 0.2.272 plays nothing of the wideband voice: it shows who is talking, and stays silent.

## Talk's channel

Talk uses the mesh's channel. A Recon can move its Talk to a channel of its own (**Talk > Channel**), carried by its second radio, to keep voice off the mesh's traffic. An OUI SPY has one radio, so it always talks on the mesh's channel.

- **Keep Talk on Mesh channel** to talk with OUI SPY boards, or with an app connected to one. A Recon on a channel of its own and a board on the mesh's channel hear each other only in pieces, if at all.
- **Recons on the same channel of their own** hear each other.
- **The app hears what its board hears.** To hear one board's voice in the app on another, both boards must be on the same channel.

## Conversations

**Talk > Chat** holds text, pictures and voice messages, in conversations:

- **The fleet's room.** Every board in the fleet, sealed under the fleet key, which every board in the fleet has.
- **A direct message** with one node, or **a group** of up to 16 with its own name, icon, colour and members. Add or take out members, or leave.
- **Private.** A direct message or a group is sealed under a key of its own (AES-256-GCM), made on the boards and never in the app. A group gets a new key whenever its members change, so someone taken out cannot read what follows. Compare a direct message's safety code with the other person: the same numbers on both mean no other board stands between you.
- **Post-quantum, always.** A direct message's key is made by its two boards with ML-KEM-768 on top of their X25519 key, so a recording of the mesh stays sealed even against a quantum computer later. Each board also has an ML-KEM identity key, so even someone who could break X25519 cannot stand between two boards. The safety code covers it, so after this update every safety code changes once: compare them again. The boards make the key in the background as soon as they hear each other, so sending stays instant. It lives only in the boards' memory and is made new every few hours. Its texts, pictures and voice go under it, and so does a group's key on its way to each member. Nothing ever goes under less: a message to a board that does not answer for a key (out of range, or on firmware from before this update) is marked **Not sent**, with **Send again** in its details. Update every board in the fleet.
- **Disappearing messages.** A timer, from 30 seconds to a week, deletes messages on the members' devices and boards.
- **Pictures**, made small for the mesh: about ten seconds on the air.
- **Voice messages.** In a direct message or a group, with nothing typed, hold the send button to talk. The over goes sealed under the conversation's key, plays for its members, and stays in the thread as a voice message.
- A long press on a conversation in the list deletes it here, or leaves a group.

## A conversation's photo

Any photo on your phone or computer can stand for a conversation. On its info page, **Choose a photo** (or **Take a photo** on a phone), then move and zoom it under the circle. A group's photo goes to its members, sealed under the group's key, as a small picture of a few KB; a direct message's stays on your device, as the name you give it does. **Remove photo** goes back to the icon. An app before 0.2.273 shows a group's photo as a picture in the thread.

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
