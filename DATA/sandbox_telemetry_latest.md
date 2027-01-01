# sandbox_telemetry_parse — 2027-01-01 17:59:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6536108 lines=9339
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4216 |
| `process_role_sample` | 4216 |
| `store_fuse_start` | 895 |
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
| `chromeBrowserPssKb` | {'int': 4216} |
| `chromeGpuPssKb` | {'int': 4216} |
| `chromeOtherPssKb` | {'int': 4216} |
| `chromeProcesses` | {'int': 4216} |
| `chromeProfiles` | {'int': 4216} |
| `chromeRendererMaxPssKb` | {'int': 4216} |
| `chromeRendererPssKb` | {'int': 4216} |
| `chromeRenderers` | {'int': 4216} |
| `chromeTabs` | {'int': 4216} |
| `chromeTabsProbedProfiles` | {'int': 4216} |
| `chromeUtilityPssKb` | {'int': 4216} |
| `desktopPssKb` | {'int': 4216} |
| `hostPssKb` | {'int': 4216} |
| `initMode` | {'str': 4216} |
| `kind` | {'str': 4216} |
| `memAvailableKb` | {'int': 4216} |
| `memTotalKb` | {'int': 4216} |
| `memoryTuning` | {'bool': 4216} |
| `otherPssKb` | {'int': 4216} |
| `processes` | {'int': 4216} |
| `pssFallbackProcesses` | {'int': 4216} |
| `pssShmemKb` | {'int': 4216} |
| `shmemKb` | {'int': 4216} |
| `systemdProcesses` | {'int': 4216} |
| `systemdPssKb` | {'int': 4216} |
| `tmpfsDevShmKb` | {'int': 4216} |
| `tmpfsOtherKb` | {'int': 4216} |
| `tmpfsRunKb` | {'int': 4216} |
| `tmpfsRunUserKb` | {'int': 4216} |
| `tmpfsTailnetKb` | {'int': 4216} |
| `tmpfsTotalUsedKb` | {'int': 4216} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4216} |
| `boundedLogPssKb` | {'int': 4216} |
| `boxNodeOtherPssKb` | {'int': 4216} |
| `boxSystemPssKb` | {'int': 4216} |
| `cookiePersistPssKb` | {'int': 4216} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4216} |
| `desktopOtherPssKb` | {'int': 4216} |
| `egressTunnelPssKb` | {'int': 4216} |
| `execDaemonPrimaryPssKb` | {'int': 4216} |
| `execDaemonWindowProcesses` | {'int': 4216} |
| `execDaemonWindowPssKb` | {'int': 4216} |
| `exitWatchPssKb` | {'int': 4216} |
| `kind` | {'str': 4216} |
| `memoryTuning` | {'bool': 4216} |
| `memoryWatchPssKb` | {'int': 4216} |
| `picomPssKb` | {'int': 4216} |
| `playwrightServerPssKb` | {'int': 4216} |
| `playwrightWorkerPssKb` | {'int': 4216} |
| `sandHostPssKb` | {'int': 4216} |
| `sessionSyncPssKb` | {'int': 4216} |
| `storeFusePssKb` | {'int': 4216} |
| `supervisorPssKb` | {'int': 4216} |
| `systemdJournaldPssKb` | {'int': 4216} |
| `systemdOtherPssKb` | {'int': 4216} |
| `trustAnchorsPssKb` | {'int': 4216} |
| `uaGovernorPssKb` | {'int': 4216} |
| `unrecognizedNodeProcesses` | {'int': 4216} |
| `unrecognizedNodePssKb` | {'int': 4216} |
| `unrecognizedOtherPssKb` | {'int': 4216} |
| `webBotAuthPssKb` | {'int': 4216} |
| `websockifyPssKb` | {'int': 4216} |
| `windowRouterPssKb` | {'int': 4216} |
| `x11vncPssKb` | {'int': 4216} |
| `xfcePanelPssKb` | {'int': 4216} |
| `xfwm4PssKb` | {'int': 4216} |
| `xvfbPssKb` | {'int': 4216} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 895} |
| `kind` | {'str': 895} |
| `source` | {'str': 895} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4216 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
