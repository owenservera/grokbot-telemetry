# sandbox_telemetry_parse — 2027-01-01 12:35:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6184236 lines=8837
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3989 |
| `process_role_sample` | 3989 |
| `store_fuse_start` | 847 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3989} |
| `chromeGpuPssKb` | {'int': 3989} |
| `chromeOtherPssKb` | {'int': 3989} |
| `chromeProcesses` | {'int': 3989} |
| `chromeProfiles` | {'int': 3989} |
| `chromeRendererMaxPssKb` | {'int': 3989} |
| `chromeRendererPssKb` | {'int': 3989} |
| `chromeRenderers` | {'int': 3989} |
| `chromeTabs` | {'int': 3989} |
| `chromeTabsProbedProfiles` | {'int': 3989} |
| `chromeUtilityPssKb` | {'int': 3989} |
| `desktopPssKb` | {'int': 3989} |
| `hostPssKb` | {'int': 3989} |
| `initMode` | {'str': 3989} |
| `kind` | {'str': 3989} |
| `memAvailableKb` | {'int': 3989} |
| `memTotalKb` | {'int': 3989} |
| `memoryTuning` | {'bool': 3989} |
| `otherPssKb` | {'int': 3989} |
| `processes` | {'int': 3989} |
| `pssFallbackProcesses` | {'int': 3989} |
| `pssShmemKb` | {'int': 3989} |
| `shmemKb` | {'int': 3989} |
| `systemdProcesses` | {'int': 3989} |
| `systemdPssKb` | {'int': 3989} |
| `tmpfsDevShmKb` | {'int': 3989} |
| `tmpfsOtherKb` | {'int': 3989} |
| `tmpfsRunKb` | {'int': 3989} |
| `tmpfsRunUserKb` | {'int': 3989} |
| `tmpfsTailnetKb` | {'int': 3989} |
| `tmpfsTotalUsedKb` | {'int': 3989} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3989} |
| `boundedLogPssKb` | {'int': 3989} |
| `boxNodeOtherPssKb` | {'int': 3989} |
| `boxSystemPssKb` | {'int': 3989} |
| `cookiePersistPssKb` | {'int': 3989} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3989} |
| `desktopOtherPssKb` | {'int': 3989} |
| `egressTunnelPssKb` | {'int': 3989} |
| `execDaemonPrimaryPssKb` | {'int': 3989} |
| `execDaemonWindowProcesses` | {'int': 3989} |
| `execDaemonWindowPssKb` | {'int': 3989} |
| `exitWatchPssKb` | {'int': 3989} |
| `kind` | {'str': 3989} |
| `memoryTuning` | {'bool': 3989} |
| `memoryWatchPssKb` | {'int': 3989} |
| `picomPssKb` | {'int': 3989} |
| `playwrightServerPssKb` | {'int': 3989} |
| `playwrightWorkerPssKb` | {'int': 3989} |
| `sandHostPssKb` | {'int': 3989} |
| `sessionSyncPssKb` | {'int': 3989} |
| `storeFusePssKb` | {'int': 3989} |
| `supervisorPssKb` | {'int': 3989} |
| `systemdJournaldPssKb` | {'int': 3989} |
| `systemdOtherPssKb` | {'int': 3989} |
| `trustAnchorsPssKb` | {'int': 3989} |
| `uaGovernorPssKb` | {'int': 3989} |
| `unrecognizedNodeProcesses` | {'int': 3989} |
| `unrecognizedNodePssKb` | {'int': 3989} |
| `unrecognizedOtherPssKb` | {'int': 3989} |
| `webBotAuthPssKb` | {'int': 3989} |
| `websockifyPssKb` | {'int': 3989} |
| `windowRouterPssKb` | {'int': 3989} |
| `x11vncPssKb` | {'int': 3989} |
| `xfcePanelPssKb` | {'int': 3989} |
| `xfwm4PssKb` | {'int': 3989} |
| `xvfbPssKb` | {'int': 3989} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 847} |
| `kind` | {'str': 847} |
| `source` | {'str': 847} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3989 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
