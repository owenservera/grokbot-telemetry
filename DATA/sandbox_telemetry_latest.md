# sandbox_telemetry_parse — 2026-12-29 22:37:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2167541 lines=3081
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1399 |
| `process_role_sample` | 1399 |
| `store_fuse_start` | 275 |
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
| `chromeBrowserPssKb` | {'int': 1399} |
| `chromeGpuPssKb` | {'int': 1399} |
| `chromeOtherPssKb` | {'int': 1399} |
| `chromeProcesses` | {'int': 1399} |
| `chromeProfiles` | {'int': 1399} |
| `chromeRendererMaxPssKb` | {'int': 1399} |
| `chromeRendererPssKb` | {'int': 1399} |
| `chromeRenderers` | {'int': 1399} |
| `chromeTabs` | {'int': 1399} |
| `chromeTabsProbedProfiles` | {'int': 1399} |
| `chromeUtilityPssKb` | {'int': 1399} |
| `desktopPssKb` | {'int': 1399} |
| `hostPssKb` | {'int': 1399} |
| `initMode` | {'str': 1399} |
| `kind` | {'str': 1399} |
| `memAvailableKb` | {'int': 1399} |
| `memTotalKb` | {'int': 1399} |
| `memoryTuning` | {'bool': 1399} |
| `otherPssKb` | {'int': 1399} |
| `processes` | {'int': 1399} |
| `pssFallbackProcesses` | {'int': 1399} |
| `pssShmemKb` | {'int': 1399} |
| `shmemKb` | {'int': 1399} |
| `systemdProcesses` | {'int': 1399} |
| `systemdPssKb` | {'int': 1399} |
| `tmpfsDevShmKb` | {'int': 1399} |
| `tmpfsOtherKb` | {'int': 1399} |
| `tmpfsRunKb` | {'int': 1399} |
| `tmpfsRunUserKb` | {'int': 1399} |
| `tmpfsTailnetKb` | {'int': 1399} |
| `tmpfsTotalUsedKb` | {'int': 1399} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1399} |
| `boundedLogPssKb` | {'int': 1399} |
| `boxNodeOtherPssKb` | {'int': 1399} |
| `boxSystemPssKb` | {'int': 1399} |
| `cookiePersistPssKb` | {'int': 1399} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1399} |
| `desktopOtherPssKb` | {'int': 1399} |
| `egressTunnelPssKb` | {'int': 1399} |
| `execDaemonPrimaryPssKb` | {'int': 1399} |
| `execDaemonWindowProcesses` | {'int': 1399} |
| `execDaemonWindowPssKb` | {'int': 1399} |
| `exitWatchPssKb` | {'int': 1399} |
| `kind` | {'str': 1399} |
| `memoryTuning` | {'bool': 1399} |
| `memoryWatchPssKb` | {'int': 1399} |
| `picomPssKb` | {'int': 1399} |
| `playwrightServerPssKb` | {'int': 1399} |
| `playwrightWorkerPssKb` | {'int': 1399} |
| `sandHostPssKb` | {'int': 1399} |
| `sessionSyncPssKb` | {'int': 1399} |
| `storeFusePssKb` | {'int': 1399} |
| `supervisorPssKb` | {'int': 1399} |
| `systemdJournaldPssKb` | {'int': 1399} |
| `systemdOtherPssKb` | {'int': 1399} |
| `trustAnchorsPssKb` | {'int': 1399} |
| `uaGovernorPssKb` | {'int': 1399} |
| `unrecognizedNodeProcesses` | {'int': 1399} |
| `unrecognizedNodePssKb` | {'int': 1399} |
| `unrecognizedOtherPssKb` | {'int': 1399} |
| `webBotAuthPssKb` | {'int': 1399} |
| `websockifyPssKb` | {'int': 1399} |
| `windowRouterPssKb` | {'int': 1399} |
| `x11vncPssKb` | {'int': 1399} |
| `xfcePanelPssKb` | {'int': 1399} |
| `xfwm4PssKb` | {'int': 1399} |
| `xvfbPssKb` | {'int': 1399} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 275} |
| `kind` | {'str': 275} |
| `source` | {'str': 275} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1399 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
