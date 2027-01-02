# sandbox_telemetry_parse — 2027-01-02 14:54:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7888222 lines=11272
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5088 |
| `process_role_sample` | 5088 |
| `store_fuse_start` | 1084 |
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
| `chromeBrowserPssKb` | {'int': 5088} |
| `chromeGpuPssKb` | {'int': 5088} |
| `chromeOtherPssKb` | {'int': 5088} |
| `chromeProcesses` | {'int': 5088} |
| `chromeProfiles` | {'int': 5088} |
| `chromeRendererMaxPssKb` | {'int': 5088} |
| `chromeRendererPssKb` | {'int': 5088} |
| `chromeRenderers` | {'int': 5088} |
| `chromeTabs` | {'int': 5088} |
| `chromeTabsProbedProfiles` | {'int': 5088} |
| `chromeUtilityPssKb` | {'int': 5088} |
| `desktopPssKb` | {'int': 5088} |
| `hostPssKb` | {'int': 5088} |
| `initMode` | {'str': 5088} |
| `kind` | {'str': 5088} |
| `memAvailableKb` | {'int': 5088} |
| `memTotalKb` | {'int': 5088} |
| `memoryTuning` | {'bool': 5088} |
| `otherPssKb` | {'int': 5088} |
| `processes` | {'int': 5088} |
| `pssFallbackProcesses` | {'int': 5088} |
| `pssShmemKb` | {'int': 5088} |
| `shmemKb` | {'int': 5088} |
| `systemdProcesses` | {'int': 5088} |
| `systemdPssKb` | {'int': 5088} |
| `tmpfsDevShmKb` | {'int': 5088} |
| `tmpfsOtherKb` | {'int': 5088} |
| `tmpfsRunKb` | {'int': 5088} |
| `tmpfsRunUserKb` | {'int': 5088} |
| `tmpfsTailnetKb` | {'int': 5088} |
| `tmpfsTotalUsedKb` | {'int': 5088} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5088} |
| `boundedLogPssKb` | {'int': 5088} |
| `boxNodeOtherPssKb` | {'int': 5088} |
| `boxSystemPssKb` | {'int': 5088} |
| `cookiePersistPssKb` | {'int': 5088} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5088} |
| `desktopOtherPssKb` | {'int': 5088} |
| `egressTunnelPssKb` | {'int': 5088} |
| `execDaemonPrimaryPssKb` | {'int': 5088} |
| `execDaemonWindowProcesses` | {'int': 5088} |
| `execDaemonWindowPssKb` | {'int': 5088} |
| `exitWatchPssKb` | {'int': 5088} |
| `kind` | {'str': 5088} |
| `memoryTuning` | {'bool': 5088} |
| `memoryWatchPssKb` | {'int': 5088} |
| `picomPssKb` | {'int': 5088} |
| `playwrightServerPssKb` | {'int': 5088} |
| `playwrightWorkerPssKb` | {'int': 5088} |
| `sandHostPssKb` | {'int': 5088} |
| `sessionSyncPssKb` | {'int': 5088} |
| `storeFusePssKb` | {'int': 5088} |
| `supervisorPssKb` | {'int': 5088} |
| `systemdJournaldPssKb` | {'int': 5088} |
| `systemdOtherPssKb` | {'int': 5088} |
| `trustAnchorsPssKb` | {'int': 5088} |
| `uaGovernorPssKb` | {'int': 5088} |
| `unrecognizedNodeProcesses` | {'int': 5088} |
| `unrecognizedNodePssKb` | {'int': 5088} |
| `unrecognizedOtherPssKb` | {'int': 5088} |
| `webBotAuthPssKb` | {'int': 5088} |
| `websockifyPssKb` | {'int': 5088} |
| `windowRouterPssKb` | {'int': 5088} |
| `x11vncPssKb` | {'int': 5088} |
| `xfcePanelPssKb` | {'int': 5088} |
| `xfwm4PssKb` | {'int': 5088} |
| `xvfbPssKb` | {'int': 5088} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1084} |
| `kind` | {'str': 1084} |
| `source` | {'str': 1084} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5088 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
