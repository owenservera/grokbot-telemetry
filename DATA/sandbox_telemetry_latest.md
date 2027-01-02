# sandbox_telemetry_parse — 2027-01-02 14:50:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7883616 lines=11266
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5085 |
| `process_role_sample` | 5085 |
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
| `chromeBrowserPssKb` | {'int': 5085} |
| `chromeGpuPssKb` | {'int': 5085} |
| `chromeOtherPssKb` | {'int': 5085} |
| `chromeProcesses` | {'int': 5085} |
| `chromeProfiles` | {'int': 5085} |
| `chromeRendererMaxPssKb` | {'int': 5085} |
| `chromeRendererPssKb` | {'int': 5085} |
| `chromeRenderers` | {'int': 5085} |
| `chromeTabs` | {'int': 5085} |
| `chromeTabsProbedProfiles` | {'int': 5085} |
| `chromeUtilityPssKb` | {'int': 5085} |
| `desktopPssKb` | {'int': 5085} |
| `hostPssKb` | {'int': 5085} |
| `initMode` | {'str': 5085} |
| `kind` | {'str': 5085} |
| `memAvailableKb` | {'int': 5085} |
| `memTotalKb` | {'int': 5085} |
| `memoryTuning` | {'bool': 5085} |
| `otherPssKb` | {'int': 5085} |
| `processes` | {'int': 5085} |
| `pssFallbackProcesses` | {'int': 5085} |
| `pssShmemKb` | {'int': 5085} |
| `shmemKb` | {'int': 5085} |
| `systemdProcesses` | {'int': 5085} |
| `systemdPssKb` | {'int': 5085} |
| `tmpfsDevShmKb` | {'int': 5085} |
| `tmpfsOtherKb` | {'int': 5085} |
| `tmpfsRunKb` | {'int': 5085} |
| `tmpfsRunUserKb` | {'int': 5085} |
| `tmpfsTailnetKb` | {'int': 5085} |
| `tmpfsTotalUsedKb` | {'int': 5085} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5085} |
| `boundedLogPssKb` | {'int': 5085} |
| `boxNodeOtherPssKb` | {'int': 5085} |
| `boxSystemPssKb` | {'int': 5085} |
| `cookiePersistPssKb` | {'int': 5085} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5085} |
| `desktopOtherPssKb` | {'int': 5085} |
| `egressTunnelPssKb` | {'int': 5085} |
| `execDaemonPrimaryPssKb` | {'int': 5085} |
| `execDaemonWindowProcesses` | {'int': 5085} |
| `execDaemonWindowPssKb` | {'int': 5085} |
| `exitWatchPssKb` | {'int': 5085} |
| `kind` | {'str': 5085} |
| `memoryTuning` | {'bool': 5085} |
| `memoryWatchPssKb` | {'int': 5085} |
| `picomPssKb` | {'int': 5085} |
| `playwrightServerPssKb` | {'int': 5085} |
| `playwrightWorkerPssKb` | {'int': 5085} |
| `sandHostPssKb` | {'int': 5085} |
| `sessionSyncPssKb` | {'int': 5085} |
| `storeFusePssKb` | {'int': 5085} |
| `supervisorPssKb` | {'int': 5085} |
| `systemdJournaldPssKb` | {'int': 5085} |
| `systemdOtherPssKb` | {'int': 5085} |
| `trustAnchorsPssKb` | {'int': 5085} |
| `uaGovernorPssKb` | {'int': 5085} |
| `unrecognizedNodeProcesses` | {'int': 5085} |
| `unrecognizedNodePssKb` | {'int': 5085} |
| `unrecognizedOtherPssKb` | {'int': 5085} |
| `webBotAuthPssKb` | {'int': 5085} |
| `websockifyPssKb` | {'int': 5085} |
| `windowRouterPssKb` | {'int': 5085} |
| `x11vncPssKb` | {'int': 5085} |
| `xfcePanelPssKb` | {'int': 5085} |
| `xfwm4PssKb` | {'int': 5085} |
| `xvfbPssKb` | {'int': 5085} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1084} |
| `kind` | {'str': 1084} |
| `source` | {'str': 1084} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5085 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
