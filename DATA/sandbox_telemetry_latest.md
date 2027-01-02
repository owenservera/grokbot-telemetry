# sandbox_telemetry_parse — 2027-01-02 05:13:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7258479 lines=10370
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4682 |
| `process_role_sample` | 4682 |
| `store_fuse_start` | 994 |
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
| `chromeBrowserPssKb` | {'int': 4682} |
| `chromeGpuPssKb` | {'int': 4682} |
| `chromeOtherPssKb` | {'int': 4682} |
| `chromeProcesses` | {'int': 4682} |
| `chromeProfiles` | {'int': 4682} |
| `chromeRendererMaxPssKb` | {'int': 4682} |
| `chromeRendererPssKb` | {'int': 4682} |
| `chromeRenderers` | {'int': 4682} |
| `chromeTabs` | {'int': 4682} |
| `chromeTabsProbedProfiles` | {'int': 4682} |
| `chromeUtilityPssKb` | {'int': 4682} |
| `desktopPssKb` | {'int': 4682} |
| `hostPssKb` | {'int': 4682} |
| `initMode` | {'str': 4682} |
| `kind` | {'str': 4682} |
| `memAvailableKb` | {'int': 4682} |
| `memTotalKb` | {'int': 4682} |
| `memoryTuning` | {'bool': 4682} |
| `otherPssKb` | {'int': 4682} |
| `processes` | {'int': 4682} |
| `pssFallbackProcesses` | {'int': 4682} |
| `pssShmemKb` | {'int': 4682} |
| `shmemKb` | {'int': 4682} |
| `systemdProcesses` | {'int': 4682} |
| `systemdPssKb` | {'int': 4682} |
| `tmpfsDevShmKb` | {'int': 4682} |
| `tmpfsOtherKb` | {'int': 4682} |
| `tmpfsRunKb` | {'int': 4682} |
| `tmpfsRunUserKb` | {'int': 4682} |
| `tmpfsTailnetKb` | {'int': 4682} |
| `tmpfsTotalUsedKb` | {'int': 4682} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4682} |
| `boundedLogPssKb` | {'int': 4682} |
| `boxNodeOtherPssKb` | {'int': 4682} |
| `boxSystemPssKb` | {'int': 4682} |
| `cookiePersistPssKb` | {'int': 4682} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4682} |
| `desktopOtherPssKb` | {'int': 4682} |
| `egressTunnelPssKb` | {'int': 4682} |
| `execDaemonPrimaryPssKb` | {'int': 4682} |
| `execDaemonWindowProcesses` | {'int': 4682} |
| `execDaemonWindowPssKb` | {'int': 4682} |
| `exitWatchPssKb` | {'int': 4682} |
| `kind` | {'str': 4682} |
| `memoryTuning` | {'bool': 4682} |
| `memoryWatchPssKb` | {'int': 4682} |
| `picomPssKb` | {'int': 4682} |
| `playwrightServerPssKb` | {'int': 4682} |
| `playwrightWorkerPssKb` | {'int': 4682} |
| `sandHostPssKb` | {'int': 4682} |
| `sessionSyncPssKb` | {'int': 4682} |
| `storeFusePssKb` | {'int': 4682} |
| `supervisorPssKb` | {'int': 4682} |
| `systemdJournaldPssKb` | {'int': 4682} |
| `systemdOtherPssKb` | {'int': 4682} |
| `trustAnchorsPssKb` | {'int': 4682} |
| `uaGovernorPssKb` | {'int': 4682} |
| `unrecognizedNodeProcesses` | {'int': 4682} |
| `unrecognizedNodePssKb` | {'int': 4682} |
| `unrecognizedOtherPssKb` | {'int': 4682} |
| `webBotAuthPssKb` | {'int': 4682} |
| `websockifyPssKb` | {'int': 4682} |
| `windowRouterPssKb` | {'int': 4682} |
| `x11vncPssKb` | {'int': 4682} |
| `xfcePanelPssKb` | {'int': 4682} |
| `xfwm4PssKb` | {'int': 4682} |
| `xvfbPssKb` | {'int': 4682} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 994} |
| `kind` | {'str': 994} |
| `source` | {'str': 994} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4682 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
