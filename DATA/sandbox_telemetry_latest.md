# sandbox_telemetry_parse — 2026-12-28 20:41:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=426935 lines=617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 275 |
| `process_role_sample` | 275 |
| `store_fuse_start` | 59 |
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
| `chromeBrowserPssKb` | {'int': 275} |
| `chromeGpuPssKb` | {'int': 275} |
| `chromeOtherPssKb` | {'int': 275} |
| `chromeProcesses` | {'int': 275} |
| `chromeProfiles` | {'int': 275} |
| `chromeRendererMaxPssKb` | {'int': 275} |
| `chromeRendererPssKb` | {'int': 275} |
| `chromeRenderers` | {'int': 275} |
| `chromeTabs` | {'int': 275} |
| `chromeTabsProbedProfiles` | {'int': 275} |
| `chromeUtilityPssKb` | {'int': 275} |
| `desktopPssKb` | {'int': 275} |
| `hostPssKb` | {'int': 275} |
| `initMode` | {'str': 275} |
| `kind` | {'str': 275} |
| `memAvailableKb` | {'int': 275} |
| `memTotalKb` | {'int': 275} |
| `memoryTuning` | {'bool': 275} |
| `otherPssKb` | {'int': 275} |
| `processes` | {'int': 275} |
| `pssFallbackProcesses` | {'int': 275} |
| `pssShmemKb` | {'int': 275} |
| `shmemKb` | {'int': 275} |
| `systemdProcesses` | {'int': 275} |
| `systemdPssKb` | {'int': 275} |
| `tmpfsDevShmKb` | {'int': 275} |
| `tmpfsOtherKb` | {'int': 275} |
| `tmpfsRunKb` | {'int': 275} |
| `tmpfsRunUserKb` | {'int': 275} |
| `tmpfsTailnetKb` | {'int': 275} |
| `tmpfsTotalUsedKb` | {'int': 275} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 275} |
| `boundedLogPssKb` | {'int': 275} |
| `boxNodeOtherPssKb` | {'int': 275} |
| `boxSystemPssKb` | {'int': 275} |
| `cookiePersistPssKb` | {'int': 275} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 275} |
| `desktopOtherPssKb` | {'int': 275} |
| `egressTunnelPssKb` | {'int': 275} |
| `execDaemonPrimaryPssKb` | {'int': 275} |
| `execDaemonWindowProcesses` | {'int': 275} |
| `execDaemonWindowPssKb` | {'int': 275} |
| `exitWatchPssKb` | {'int': 275} |
| `kind` | {'str': 275} |
| `memoryTuning` | {'bool': 275} |
| `memoryWatchPssKb` | {'int': 275} |
| `picomPssKb` | {'int': 275} |
| `playwrightServerPssKb` | {'int': 275} |
| `playwrightWorkerPssKb` | {'int': 275} |
| `sandHostPssKb` | {'int': 275} |
| `sessionSyncPssKb` | {'int': 275} |
| `storeFusePssKb` | {'int': 275} |
| `supervisorPssKb` | {'int': 275} |
| `systemdJournaldPssKb` | {'int': 275} |
| `systemdOtherPssKb` | {'int': 275} |
| `trustAnchorsPssKb` | {'int': 275} |
| `uaGovernorPssKb` | {'int': 275} |
| `unrecognizedNodeProcesses` | {'int': 275} |
| `unrecognizedNodePssKb` | {'int': 275} |
| `unrecognizedOtherPssKb` | {'int': 275} |
| `webBotAuthPssKb` | {'int': 275} |
| `websockifyPssKb` | {'int': 275} |
| `windowRouterPssKb` | {'int': 275} |
| `x11vncPssKb` | {'int': 275} |
| `xfcePanelPssKb` | {'int': 275} |
| `xfwm4PssKb` | {'int': 275} |
| `xvfbPssKb` | {'int': 275} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 59} |
| `kind` | {'str': 59} |
| `source` | {'str': 59} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=275 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
