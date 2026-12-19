# Changelog

## [0.1.8]

- Built with trunk-recorder-plugin 0.24.0 (plugin API 2): every call it is given is now reported on exactly
  once, by the plugin's `call_concluded` itself. Needs Trunk Recorder Pro 0.8.0 or later.
- A call is done when its script exits, even if something the script left running (`cmd &`) still holds its
  output: that used to stop the queue, so later calls were never reported. Start such a process with its output
  redirected (`cmd >/dev/null 2>&1 &`). Output that isn't UTF-8 is logged instead of dropped.

## [0.1.7]

- Built with trunk-recorder-plugin 0.20.0, so it keeps working when a later recorder adds a kind of system,
  a reason or a mode it doesn't know. Needs Trunk Recorder Pro newer than v0.5.3.

## [0.1.6]

- **Asks for the WAV itself.** The recorder wrote a call's WAV beside its M4A for this plugin by its id; it now
  goes by what a plugin's manifest asks for, and this one asks for both `m4a` and `wav`, so the script is still
  given the call's WAV whether or not you keep WAVs.
- Built with trunk-recorder-plugin 0.19.0: needs Trunk Recorder Pro newer than v0.5.3.

## [0.1.5]

- **Short, stable reasons for failed calls.** Trunk Recorder Pro after 0.5.1 counts a plugin's calls by the
  reason it gives, on its card: a failed call is now "the script ended with exit status N" (or "was
  killed", or "asked to try again later") without the script's last line. What the script printed is in the
  log, as before.

## [0.1.4]

- Built with trunk-recorder-plugin 0.5.0, for Trunk Recorder Pro v0.2.0: systems are numbered
  from 0 there, conventional ones too, and the call record names every field the recorder writes.

## [0.1.3]

- A system's sites: Trunk Recorder Pro now has systems with several sites, and a
  call heard on more than one is saved once, in the system's folder. Scripts get
  `SHORT_NAME`, `SITE` (the site the call was kept from) and `TALKGROUP` in
  their environment, so one can tell sites apart without reading the JSON.
- Built with trunk-recorder-plugin 0.4.0.

## [0.1.2]

- A system can override the script and the time limit (a script set in the system's own settings still comes first).
- Built with trunk-recorder-plugin 0.3.0.

## [0.1.0]

- Runs a script on each recorded call with the call's WAV, JSON and M4A paths,
  as Trunk Recorder's `uploadScript` does; one script for every system, or
  one per system.
- Arguments of your own, quoted as a shell would.
- A time limit; failures report what the script printed last.
- Exit status 75 tries the call again later.
