# sandbox_telemetry_parse — 2026-12-28 15:28:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=76584 lines=115
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 49 |
| `process_role_sample` | 49 |
| `store_fuse_start` | 9 |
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
| `chromeBrowserPssKb` | {'int': 49} |
| `chromeGpuPssKb` | {'int': 49} |
| `chromeOtherPssKb` | {'int': 49} |
| `chromeProcesses` | {'int': 49} |
| `chromeProfiles` | {'int': 49} |
| `chromeRendererMaxPssKb` | {'int': 49} |
| `chromeRendererPssKb` | {'int': 49} |
| `chromeRenderers` | {'int': 49} |
| `chromeTabs` | {'int': 49} |
| `chromeTabsProbedProfiles` | {'int': 49} |
| `chromeUtilityPssKb` | {'int': 49} |
| `desktopPssKb` | {'int': 49} |
| `hostPssKb` | {'int': 49} |
| `initMode` | {'str': 49} |
| `kind` | {'str': 49} |
| `memAvailableKb` | {'int': 49} |
| `memTotalKb` | {'int': 49} |
| `memoryTuning` | {'bool': 49} |
| `otherPssKb` | {'int': 49} |
| `processes` | {'int': 49} |
| `pssFallbackProcesses` | {'int': 49} |
| `pssShmemKb` | {'int': 49} |
| `shmemKb` | {'int': 49} |
| `systemdProcesses` | {'int': 49} |
| `systemdPssKb` | {'int': 49} |
| `tmpfsDevShmKb` | {'int': 49} |
| `tmpfsOtherKb` | {'int': 49} |
| `tmpfsRunKb` | {'int': 49} |
| `tmpfsRunUserKb` | {'int': 49} |
| `tmpfsTailnetKb` | {'int': 49} |
| `tmpfsTotalUsedKb` | {'int': 49} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 49} |
| `boundedLogPssKb` | {'int': 49} |
| `boxNodeOtherPssKb` | {'int': 49} |
| `boxSystemPssKb` | {'int': 49} |
| `cookiePersistPssKb` | {'int': 49} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 49} |
| `desktopOtherPssKb` | {'int': 49} |
| `egressTunnelPssKb` | {'int': 49} |
| `execDaemonPrimaryPssKb` | {'int': 49} |
| `execDaemonWindowProcesses` | {'int': 49} |
| `execDaemonWindowPssKb` | {'int': 49} |
| `exitWatchPssKb` | {'int': 49} |
| `kind` | {'str': 49} |
| `memoryTuning` | {'bool': 49} |
| `memoryWatchPssKb` | {'int': 49} |
| `picomPssKb` | {'int': 49} |
| `playwrightServerPssKb` | {'int': 49} |
| `playwrightWorkerPssKb` | {'int': 49} |
| `sandHostPssKb` | {'int': 49} |
| `sessionSyncPssKb` | {'int': 49} |
| `storeFusePssKb` | {'int': 49} |
| `supervisorPssKb` | {'int': 49} |
| `systemdJournaldPssKb` | {'int': 49} |
| `systemdOtherPssKb` | {'int': 49} |
| `trustAnchorsPssKb` | {'int': 49} |
| `uaGovernorPssKb` | {'int': 49} |
| `unrecognizedNodeProcesses` | {'int': 49} |
| `unrecognizedNodePssKb` | {'int': 49} |
| `unrecognizedOtherPssKb` | {'int': 49} |
| `webBotAuthPssKb` | {'int': 49} |
| `websockifyPssKb` | {'int': 49} |
| `windowRouterPssKb` | {'int': 49} |
| `x11vncPssKb` | {'int': 49} |
| `xfcePanelPssKb` | {'int': 49} |
| `xfwm4PssKb` | {'int': 49} |
| `xvfbPssKb` | {'int': 49} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 9} |
| `kind` | {'str': 9} |
| `source` | {'str': 9} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=49 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
