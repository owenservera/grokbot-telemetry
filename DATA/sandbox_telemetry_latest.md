# sandbox_telemetry_parse — 2026-12-29 00:34:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=693491 lines=996
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 447 |
| `process_role_sample` | 447 |
| `store_fuse_start` | 94 |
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
| `chromeBrowserPssKb` | {'int': 447} |
| `chromeGpuPssKb` | {'int': 447} |
| `chromeOtherPssKb` | {'int': 447} |
| `chromeProcesses` | {'int': 447} |
| `chromeProfiles` | {'int': 447} |
| `chromeRendererMaxPssKb` | {'int': 447} |
| `chromeRendererPssKb` | {'int': 447} |
| `chromeRenderers` | {'int': 447} |
| `chromeTabs` | {'int': 447} |
| `chromeTabsProbedProfiles` | {'int': 447} |
| `chromeUtilityPssKb` | {'int': 447} |
| `desktopPssKb` | {'int': 447} |
| `hostPssKb` | {'int': 447} |
| `initMode` | {'str': 447} |
| `kind` | {'str': 447} |
| `memAvailableKb` | {'int': 447} |
| `memTotalKb` | {'int': 447} |
| `memoryTuning` | {'bool': 447} |
| `otherPssKb` | {'int': 447} |
| `processes` | {'int': 447} |
| `pssFallbackProcesses` | {'int': 447} |
| `pssShmemKb` | {'int': 447} |
| `shmemKb` | {'int': 447} |
| `systemdProcesses` | {'int': 447} |
| `systemdPssKb` | {'int': 447} |
| `tmpfsDevShmKb` | {'int': 447} |
| `tmpfsOtherKb` | {'int': 447} |
| `tmpfsRunKb` | {'int': 447} |
| `tmpfsRunUserKb` | {'int': 447} |
| `tmpfsTailnetKb` | {'int': 447} |
| `tmpfsTotalUsedKb` | {'int': 447} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 447} |
| `boundedLogPssKb` | {'int': 447} |
| `boxNodeOtherPssKb` | {'int': 447} |
| `boxSystemPssKb` | {'int': 447} |
| `cookiePersistPssKb` | {'int': 447} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 447} |
| `desktopOtherPssKb` | {'int': 447} |
| `egressTunnelPssKb` | {'int': 447} |
| `execDaemonPrimaryPssKb` | {'int': 447} |
| `execDaemonWindowProcesses` | {'int': 447} |
| `execDaemonWindowPssKb` | {'int': 447} |
| `exitWatchPssKb` | {'int': 447} |
| `kind` | {'str': 447} |
| `memoryTuning` | {'bool': 447} |
| `memoryWatchPssKb` | {'int': 447} |
| `picomPssKb` | {'int': 447} |
| `playwrightServerPssKb` | {'int': 447} |
| `playwrightWorkerPssKb` | {'int': 447} |
| `sandHostPssKb` | {'int': 447} |
| `sessionSyncPssKb` | {'int': 447} |
| `storeFusePssKb` | {'int': 447} |
| `supervisorPssKb` | {'int': 447} |
| `systemdJournaldPssKb` | {'int': 447} |
| `systemdOtherPssKb` | {'int': 447} |
| `trustAnchorsPssKb` | {'int': 447} |
| `uaGovernorPssKb` | {'int': 447} |
| `unrecognizedNodeProcesses` | {'int': 447} |
| `unrecognizedNodePssKb` | {'int': 447} |
| `unrecognizedOtherPssKb` | {'int': 447} |
| `webBotAuthPssKb` | {'int': 447} |
| `websockifyPssKb` | {'int': 447} |
| `windowRouterPssKb` | {'int': 447} |
| `x11vncPssKb` | {'int': 447} |
| `xfcePanelPssKb` | {'int': 447} |
| `xfwm4PssKb` | {'int': 447} |
| `xvfbPssKb` | {'int': 447} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 94} |
| `kind` | {'str': 94} |
| `source` | {'str': 94} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=447 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
