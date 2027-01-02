# sandbox_telemetry_parse — 2027-01-02 03:42:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7163790 lines=10234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4621 |
| `process_role_sample` | 4621 |
| `store_fuse_start` | 980 |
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
| `chromeBrowserPssKb` | {'int': 4621} |
| `chromeGpuPssKb` | {'int': 4621} |
| `chromeOtherPssKb` | {'int': 4621} |
| `chromeProcesses` | {'int': 4621} |
| `chromeProfiles` | {'int': 4621} |
| `chromeRendererMaxPssKb` | {'int': 4621} |
| `chromeRendererPssKb` | {'int': 4621} |
| `chromeRenderers` | {'int': 4621} |
| `chromeTabs` | {'int': 4621} |
| `chromeTabsProbedProfiles` | {'int': 4621} |
| `chromeUtilityPssKb` | {'int': 4621} |
| `desktopPssKb` | {'int': 4621} |
| `hostPssKb` | {'int': 4621} |
| `initMode` | {'str': 4621} |
| `kind` | {'str': 4621} |
| `memAvailableKb` | {'int': 4621} |
| `memTotalKb` | {'int': 4621} |
| `memoryTuning` | {'bool': 4621} |
| `otherPssKb` | {'int': 4621} |
| `processes` | {'int': 4621} |
| `pssFallbackProcesses` | {'int': 4621} |
| `pssShmemKb` | {'int': 4621} |
| `shmemKb` | {'int': 4621} |
| `systemdProcesses` | {'int': 4621} |
| `systemdPssKb` | {'int': 4621} |
| `tmpfsDevShmKb` | {'int': 4621} |
| `tmpfsOtherKb` | {'int': 4621} |
| `tmpfsRunKb` | {'int': 4621} |
| `tmpfsRunUserKb` | {'int': 4621} |
| `tmpfsTailnetKb` | {'int': 4621} |
| `tmpfsTotalUsedKb` | {'int': 4621} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4621} |
| `boundedLogPssKb` | {'int': 4621} |
| `boxNodeOtherPssKb` | {'int': 4621} |
| `boxSystemPssKb` | {'int': 4621} |
| `cookiePersistPssKb` | {'int': 4621} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4621} |
| `desktopOtherPssKb` | {'int': 4621} |
| `egressTunnelPssKb` | {'int': 4621} |
| `execDaemonPrimaryPssKb` | {'int': 4621} |
| `execDaemonWindowProcesses` | {'int': 4621} |
| `execDaemonWindowPssKb` | {'int': 4621} |
| `exitWatchPssKb` | {'int': 4621} |
| `kind` | {'str': 4621} |
| `memoryTuning` | {'bool': 4621} |
| `memoryWatchPssKb` | {'int': 4621} |
| `picomPssKb` | {'int': 4621} |
| `playwrightServerPssKb` | {'int': 4621} |
| `playwrightWorkerPssKb` | {'int': 4621} |
| `sandHostPssKb` | {'int': 4621} |
| `sessionSyncPssKb` | {'int': 4621} |
| `storeFusePssKb` | {'int': 4621} |
| `supervisorPssKb` | {'int': 4621} |
| `systemdJournaldPssKb` | {'int': 4621} |
| `systemdOtherPssKb` | {'int': 4621} |
| `trustAnchorsPssKb` | {'int': 4621} |
| `uaGovernorPssKb` | {'int': 4621} |
| `unrecognizedNodeProcesses` | {'int': 4621} |
| `unrecognizedNodePssKb` | {'int': 4621} |
| `unrecognizedOtherPssKb` | {'int': 4621} |
| `webBotAuthPssKb` | {'int': 4621} |
| `websockifyPssKb` | {'int': 4621} |
| `windowRouterPssKb` | {'int': 4621} |
| `x11vncPssKb` | {'int': 4621} |
| `xfcePanelPssKb` | {'int': 4621} |
| `xfwm4PssKb` | {'int': 4621} |
| `xvfbPssKb` | {'int': 4621} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 980} |
| `kind` | {'str': 980} |
| `source` | {'str': 980} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4621 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
