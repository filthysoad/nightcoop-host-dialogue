# NightCoop Host Dialogue

A host-only addon for Cyberpunk 2077’s NightCoop mod. After the host confirms a shared dialogue choice, the addon calls NightCoop’s built-in override so the group can move on without waiting for guest votes.

[Download the Windows ZIP](NightCoop-Host-Dialogue-filthysoad-1.0.0.zip?raw=true)

## Compatibility

- Cyberpunk 2077 **2.5**, Windows x64, executable version `3.0.88.46235`
- **NightCoop 0.2.2-beta**, protocol **201**, build `a5fcc9a8`
- Guests need the matching NightCoop release. Only the host installs this addon.

## Install and remove

Close the game. Extract the ZIP and merge its `red4ext` folder into the game directory on the host PC. To remove the addon, close the game and delete `red4ext/plugins/NightCoopHostDialogue`. The ZIP includes detailed instructions.

## Testing

The Windows harness verified the host and guest checks and that the addon stays inactive on mismatched builds. Live co-op testing is still pending. The addon addresses the wait for dialogue votes. General latency and desync are outside its scope.

ZIP SHA-256

`749d881727f390b6e932ebb9b0f9a2ed2f01fb80f34db0d27c96759fee1d4cdc`
