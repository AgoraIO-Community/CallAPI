# Call API Sample

## Overview

Use a call-oriented API layer around Agora RTC to start, accept, and manage real-time calls.

Repository: [AgoraIO-Community/CallAPI](https://github.com/AgoraIO-Community/CallAPI)

## Prerequisites and Setup

1. Enable the Agora RTC and Signaling services for your test project. Choose the platform guide; optional Agora Chat signaling needs its own App Key.
2. For Android, open `Android/` and fill `AG_APP_ID`, `AG_APP_CERTIFICATE` and optional `IM_APP_KEY` in `Android/gradle.properties`. Sync and run on Android 7.0 or later.
3. For iOS, configure `iOS/Example/CallAPI/KeyCenter.swift`, install the dependencies as described in `iOS/README.md`, and open the generated workspace with valid signing.
4. Log in with distinct user IDs on two clients, then exercise the call invitation flow. The optional Java backend examples have separate Docker/Ubuntu prerequisites.

## What To Check

- Test call, accept, reject, cancel, timeout and hang-up transitions.
- Verify remote media starts after an accepted call and stops on termination.
- Test a second call and token renewal without stale invitation or channel state.

## Integration Notes

CallAPI coordinates one-to-one call invitations and RTC media. Test both signaling and media state; a manual channel join alone does not validate this recipe.

Keep App Certificates, customer secrets and privileged token generation on a trusted backend for production. Use only your own test credentials while configuring historical demos; do not commit them. Preserve the sample's existing dependency versions and lifecycle until a separate migration is tested.

## Source References

- [README.md](../../README.md)
- [Android/README.md](../../Android/README.md)
- [iOS/README.md](../../iOS/README.md)
- [Backend/README.md](../../Backend/README.md)

## Validation Status

This recipe was checked against the repository's source and setup documents. The platform build and live service/device flow have not been run as part of this documentation change. Complete the checks above in an environment with the required SDKs, hardware and service access before treating it as a validated deployment.

## Implementation Prompt

```text
You are working in AgoraIO-Community/CallAPI. Use docs/ai/RECIPE.md and its linked source files to adapt the Call API Sample reference to this project.

Start by inspecting the actual sample directory and configuration described above. Resolve its listed missing prerequisites before claiming it is runnable. Preserve the existing architecture and compatible dependency versions. Implement the recipe's feature-specific flow, permissions and resource cleanup. Use a trusted backend for privileged credentials and tokens in production.

Run the repository-specific build or launch flow, then perform each What To Check item. Report the commands run, the observed results and anything blocked by service access, hardware or incomplete sample code. Do not claim live validation from a documentation or catalog build alone.
```
