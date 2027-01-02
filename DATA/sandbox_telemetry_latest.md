# sandbox_telemetry_parse — 2027-01-02 12:20:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7731223 lines=11044
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4987 |
| `process_role_sample` | 4987 |
| `store_fuse_start` | 1058 |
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
| `chromeBrowserPssKb` | {'int': 4987} |
| `chromeGpuPssKb` | {'int': 4987} |
| `chromeOtherPssKb` | {'int': 4987} |
| `chromeProcesses` | {'int': 4987} |
| `chromeProfiles` | {'int': 4987} |
| `chromeRendererMaxPssKb` | {'int': 4987} |
| `chromeRendererPssKb` | {'int': 4987} |
| `chromeRenderers` | {'int': 4987} |
| `chromeTabs` | {'int': 4987} |
| `chromeTabsProbedProfiles` | {'int': 4987} |
| `chromeUtilityPssKb` | {'int': 4987} |
| `desktopPssKb` | {'int': 4987} |
| `hostPssKb` | {'int': 4987} |
| `initMode` | {'str': 4987} |
| `kind` | {'str': 4987} |
| `memAvailableKb` | {'int': 4987} |
| `memTotalKb` | {'int': 4987} |
| `memoryTuning` | {'bool': 4987} |
| `otherPssKb` | {'int': 4987} |
| `processes` | {'int': 4987} |
| `pssFallbackProcesses` | {'int': 4987} |
| `pssShmemKb` | {'int': 4987} |
| `shmemKb` | {'int': 4987} |
| `systemdProcesses` | {'int': 4987} |
| `systemdPssKb` | {'int': 4987} |
| `tmpfsDevShmKb` | {'int': 4987} |
| `tmpfsOtherKb` | {'int': 4987} |
| `tmpfsRunKb` | {'int': 4987} |
| `tmpfsRunUserKb` | {'int': 4987} |
| `tmpfsTailnetKb` | {'int': 4987} |
| `tmpfsTotalUsedKb` | {'int': 4987} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4987} |
| `boundedLogPssKb` | {'int': 4987} |
| `boxNodeOtherPssKb` | {'int': 4987} |
| `boxSystemPssKb` | {'int': 4987} |
| `cookiePersistPssKb` | {'int': 4987} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4987} |
| `desktopOtherPssKb` | {'int': 4987} |
| `egressTunnelPssKb` | {'int': 4987} |
| `execDaemonPrimaryPssKb` | {'int': 4987} |
| `execDaemonWindowProcesses` | {'int': 4987} |
| `execDaemonWindowPssKb` | {'int': 4987} |
| `exitWatchPssKb` | {'int': 4987} |
| `kind` | {'str': 4987} |
| `memoryTuning` | {'bool': 4987} |
| `memoryWatchPssKb` | {'int': 4987} |
| `picomPssKb` | {'int': 4987} |
| `playwrightServerPssKb` | {'int': 4987} |
| `playwrightWorkerPssKb` | {'int': 4987} |
| `sandHostPssKb` | {'int': 4987} |
| `sessionSyncPssKb` | {'int': 4987} |
| `storeFusePssKb` | {'int': 4987} |
| `supervisorPssKb` | {'int': 4987} |
| `systemdJournaldPssKb` | {'int': 4987} |
| `systemdOtherPssKb` | {'int': 4987} |
| `trustAnchorsPssKb` | {'int': 4987} |
| `uaGovernorPssKb` | {'int': 4987} |
| `unrecognizedNodeProcesses` | {'int': 4987} |
| `unrecognizedNodePssKb` | {'int': 4987} |
| `unrecognizedOtherPssKb` | {'int': 4987} |
| `webBotAuthPssKb` | {'int': 4987} |
| `websockifyPssKb` | {'int': 4987} |
| `windowRouterPssKb` | {'int': 4987} |
| `x11vncPssKb` | {'int': 4987} |
| `xfcePanelPssKb` | {'int': 4987} |
| `xfwm4PssKb` | {'int': 4987} |
| `xvfbPssKb` | {'int': 4987} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1058} |
| `kind` | {'str': 1058} |
| `source` | {'str': 1058} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4987 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
