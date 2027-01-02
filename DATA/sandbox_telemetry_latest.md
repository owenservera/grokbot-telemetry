# sandbox_telemetry_parse — 2027-01-02 11:27:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7675332 lines=10963
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4951 |
| `process_role_sample` | 4951 |
| `store_fuse_start` | 1049 |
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
| `chromeBrowserPssKb` | {'int': 4951} |
| `chromeGpuPssKb` | {'int': 4951} |
| `chromeOtherPssKb` | {'int': 4951} |
| `chromeProcesses` | {'int': 4951} |
| `chromeProfiles` | {'int': 4951} |
| `chromeRendererMaxPssKb` | {'int': 4951} |
| `chromeRendererPssKb` | {'int': 4951} |
| `chromeRenderers` | {'int': 4951} |
| `chromeTabs` | {'int': 4951} |
| `chromeTabsProbedProfiles` | {'int': 4951} |
| `chromeUtilityPssKb` | {'int': 4951} |
| `desktopPssKb` | {'int': 4951} |
| `hostPssKb` | {'int': 4951} |
| `initMode` | {'str': 4951} |
| `kind` | {'str': 4951} |
| `memAvailableKb` | {'int': 4951} |
| `memTotalKb` | {'int': 4951} |
| `memoryTuning` | {'bool': 4951} |
| `otherPssKb` | {'int': 4951} |
| `processes` | {'int': 4951} |
| `pssFallbackProcesses` | {'int': 4951} |
| `pssShmemKb` | {'int': 4951} |
| `shmemKb` | {'int': 4951} |
| `systemdProcesses` | {'int': 4951} |
| `systemdPssKb` | {'int': 4951} |
| `tmpfsDevShmKb` | {'int': 4951} |
| `tmpfsOtherKb` | {'int': 4951} |
| `tmpfsRunKb` | {'int': 4951} |
| `tmpfsRunUserKb` | {'int': 4951} |
| `tmpfsTailnetKb` | {'int': 4951} |
| `tmpfsTotalUsedKb` | {'int': 4951} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4951} |
| `boundedLogPssKb` | {'int': 4951} |
| `boxNodeOtherPssKb` | {'int': 4951} |
| `boxSystemPssKb` | {'int': 4951} |
| `cookiePersistPssKb` | {'int': 4951} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4951} |
| `desktopOtherPssKb` | {'int': 4951} |
| `egressTunnelPssKb` | {'int': 4951} |
| `execDaemonPrimaryPssKb` | {'int': 4951} |
| `execDaemonWindowProcesses` | {'int': 4951} |
| `execDaemonWindowPssKb` | {'int': 4951} |
| `exitWatchPssKb` | {'int': 4951} |
| `kind` | {'str': 4951} |
| `memoryTuning` | {'bool': 4951} |
| `memoryWatchPssKb` | {'int': 4951} |
| `picomPssKb` | {'int': 4951} |
| `playwrightServerPssKb` | {'int': 4951} |
| `playwrightWorkerPssKb` | {'int': 4951} |
| `sandHostPssKb` | {'int': 4951} |
| `sessionSyncPssKb` | {'int': 4951} |
| `storeFusePssKb` | {'int': 4951} |
| `supervisorPssKb` | {'int': 4951} |
| `systemdJournaldPssKb` | {'int': 4951} |
| `systemdOtherPssKb` | {'int': 4951} |
| `trustAnchorsPssKb` | {'int': 4951} |
| `uaGovernorPssKb` | {'int': 4951} |
| `unrecognizedNodeProcesses` | {'int': 4951} |
| `unrecognizedNodePssKb` | {'int': 4951} |
| `unrecognizedOtherPssKb` | {'int': 4951} |
| `webBotAuthPssKb` | {'int': 4951} |
| `websockifyPssKb` | {'int': 4951} |
| `windowRouterPssKb` | {'int': 4951} |
| `x11vncPssKb` | {'int': 4951} |
| `xfcePanelPssKb` | {'int': 4951} |
| `xfwm4PssKb` | {'int': 4951} |
| `xvfbPssKb` | {'int': 4951} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1049} |
| `kind` | {'str': 1049} |
| `source` | {'str': 1049} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4951 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
