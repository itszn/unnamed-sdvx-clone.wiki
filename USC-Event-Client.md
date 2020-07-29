This is the docs for the USC Event Client (USC-ec) Fork:

## Should I use this?

There are two reasons to use the event client:
1. If you are running some kind of event and want to stream the competitors
2. If you are playing in some kind of an event where they are using the Event Client to stream

Other than that this client functions as a normal USC client

## Setup
USC-ec runs just as the normal USC client runs, you can copy and rename the `usc-game.exe` into your main usc directory (for example name it `usc-event.exe`)

If you are streaming the client, make sure to copy the `PlaybackDefault` skin as well.

You can also play out of the Event Client directory. Just make sure to copy over your config and update the song path

## Streaming How To

Using USC-ec create a new multiplayer room. This room will only allow other USC-ec users to join. Then open the chat with `f8` and type `/ref`. This will mark you as a ref and not a player. Finally hit `f10` to start the stream client. This will automatically connect to the room and wait for players.

__The client only supports 2 players for now, any others will be ignored__

The stream client will automatically handle results screen navigation, so you should just be able to leave it alone and let it do its thing.