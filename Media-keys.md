# Media Keys

### Server version >= 1.0.0

Tested on Windows 10 64 bit

Media keys (Volume up, down, mute etc...) work, if the process target is set to an actual windows process. Setting the process target to desktop, or directx application does not work.

Starting from server version 1.0.0, you can override the configuration wide process target for each input you create.

You can set the configuration wide process target to a game of your choice, and then set process target separately on a volume input, by choosing Yes on Override process, No on Bring to foreground and target for example Idle process.
