# sandbox_telemetry_parse — 2026-12-28 19:35:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=354058 lines=513
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 228 |
| `process_role_sample` | 228 |
| `store_fuse_start` | 49 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 228} |
| `chromeGpuPssKb` | {'int': 228} |
| `chromeOtherPssKb` | {'int': 228} |
| `chromeProcesses` | {'int': 228} |
| `chromeProfiles` | {'int': 228} |
| `chromeRendererMaxPssKb` | {'int': 228} |
| `chromeRendererPssKb` | {'int': 228} |
| `chromeRenderers` | {'int': 228} |
| `chromeTabs` | {'int': 228} |
| `chromeTabsProbedProfiles` | {'int': 228} |
| `chromeUtilityPssKb` | {'int': 228} |
| `desktopPssKb` | {'int': 228} |
| `hostPssKb` | {'int': 228} |
| `initMode` | {'str': 228} |
| `kind` | {'str': 228} |
| `memAvailableKb` | {'int': 228} |
| `memTotalKb` | {'int': 228} |
| `memoryTuning` | {'bool': 228} |
| `otherPssKb` | {'int': 228} |
| `processes` | {'int': 228} |
| `pssFallbackProcesses` | {'int': 228} |
| `pssShmemKb` | {'int': 228} |
| `shmemKb` | {'int': 228} |
| `systemdProcesses` | {'int': 228} |
| `systemdPssKb` | {'int': 228} |
| `tmpfsDevShmKb` | {'int': 228} |
| `tmpfsOtherKb` | {'int': 228} |
| `tmpfsRunKb` | {'int': 228} |
| `tmpfsRunUserKb` | {'int': 228} |
| `tmpfsTailnetKb` | {'int': 228} |
| `tmpfsTotalUsedKb` | {'int': 228} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 228} |
| `boundedLogPssKb` | {'int': 228} |
| `boxNodeOtherPssKb` | {'int': 228} |
| `boxSystemPssKb` | {'int': 228} |
| `cookiePersistPssKb` | {'int': 228} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 228} |
| `desktopOtherPssKb` | {'int': 228} |
| `egressTunnelPssKb` | {'int': 228} |
| `execDaemonPrimaryPssKb` | {'int': 228} |
| `execDaemonWindowProcesses` | {'int': 228} |
| `execDaemonWindowPssKb` | {'int': 228} |
| `exitWatchPssKb` | {'int': 228} |
| `kind` | {'str': 228} |
| `memoryTuning` | {'bool': 228} |
| `memoryWatchPssKb` | {'int': 228} |
| `picomPssKb` | {'int': 228} |
| `playwrightServerPssKb` | {'int': 228} |
| `playwrightWorkerPssKb` | {'int': 228} |
| `sandHostPssKb` | {'int': 228} |
| `sessionSyncPssKb` | {'int': 228} |
| `storeFusePssKb` | {'int': 228} |
| `supervisorPssKb` | {'int': 228} |
| `systemdJournaldPssKb` | {'int': 228} |
| `systemdOtherPssKb` | {'int': 228} |
| `trustAnchorsPssKb` | {'int': 228} |
| `uaGovernorPssKb` | {'int': 228} |
| `unrecognizedNodeProcesses` | {'int': 228} |
| `unrecognizedNodePssKb` | {'int': 228} |
| `unrecognizedOtherPssKb` | {'int': 228} |
| `webBotAuthPssKb` | {'int': 228} |
| `websockifyPssKb` | {'int': 228} |
| `windowRouterPssKb` | {'int': 228} |
| `x11vncPssKb` | {'int': 228} |
| `xfcePanelPssKb` | {'int': 228} |
| `xfwm4PssKb` | {'int': 228} |
| `xvfbPssKb` | {'int': 228} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 49} |
| `kind` | {'str': 49} |
| `source` | {'str': 49} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=228 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
