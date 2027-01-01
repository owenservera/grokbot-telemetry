# sandbox_telemetry_parse — 2027-01-01 08:42:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5948093 lines=8493
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3837 |
| `process_role_sample` | 3837 |
| `store_fuse_start` | 807 |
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
| `chromeBrowserPssKb` | {'int': 3837} |
| `chromeGpuPssKb` | {'int': 3837} |
| `chromeOtherPssKb` | {'int': 3837} |
| `chromeProcesses` | {'int': 3837} |
| `chromeProfiles` | {'int': 3837} |
| `chromeRendererMaxPssKb` | {'int': 3837} |
| `chromeRendererPssKb` | {'int': 3837} |
| `chromeRenderers` | {'int': 3837} |
| `chromeTabs` | {'int': 3837} |
| `chromeTabsProbedProfiles` | {'int': 3837} |
| `chromeUtilityPssKb` | {'int': 3837} |
| `desktopPssKb` | {'int': 3837} |
| `hostPssKb` | {'int': 3837} |
| `initMode` | {'str': 3837} |
| `kind` | {'str': 3837} |
| `memAvailableKb` | {'int': 3837} |
| `memTotalKb` | {'int': 3837} |
| `memoryTuning` | {'bool': 3837} |
| `otherPssKb` | {'int': 3837} |
| `processes` | {'int': 3837} |
| `pssFallbackProcesses` | {'int': 3837} |
| `pssShmemKb` | {'int': 3837} |
| `shmemKb` | {'int': 3837} |
| `systemdProcesses` | {'int': 3837} |
| `systemdPssKb` | {'int': 3837} |
| `tmpfsDevShmKb` | {'int': 3837} |
| `tmpfsOtherKb` | {'int': 3837} |
| `tmpfsRunKb` | {'int': 3837} |
| `tmpfsRunUserKb` | {'int': 3837} |
| `tmpfsTailnetKb` | {'int': 3837} |
| `tmpfsTotalUsedKb` | {'int': 3837} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3837} |
| `boundedLogPssKb` | {'int': 3837} |
| `boxNodeOtherPssKb` | {'int': 3837} |
| `boxSystemPssKb` | {'int': 3837} |
| `cookiePersistPssKb` | {'int': 3837} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3837} |
| `desktopOtherPssKb` | {'int': 3837} |
| `egressTunnelPssKb` | {'int': 3837} |
| `execDaemonPrimaryPssKb` | {'int': 3837} |
| `execDaemonWindowProcesses` | {'int': 3837} |
| `execDaemonWindowPssKb` | {'int': 3837} |
| `exitWatchPssKb` | {'int': 3837} |
| `kind` | {'str': 3837} |
| `memoryTuning` | {'bool': 3837} |
| `memoryWatchPssKb` | {'int': 3837} |
| `picomPssKb` | {'int': 3837} |
| `playwrightServerPssKb` | {'int': 3837} |
| `playwrightWorkerPssKb` | {'int': 3837} |
| `sandHostPssKb` | {'int': 3837} |
| `sessionSyncPssKb` | {'int': 3837} |
| `storeFusePssKb` | {'int': 3837} |
| `supervisorPssKb` | {'int': 3837} |
| `systemdJournaldPssKb` | {'int': 3837} |
| `systemdOtherPssKb` | {'int': 3837} |
| `trustAnchorsPssKb` | {'int': 3837} |
| `uaGovernorPssKb` | {'int': 3837} |
| `unrecognizedNodeProcesses` | {'int': 3837} |
| `unrecognizedNodePssKb` | {'int': 3837} |
| `unrecognizedOtherPssKb` | {'int': 3837} |
| `webBotAuthPssKb` | {'int': 3837} |
| `websockifyPssKb` | {'int': 3837} |
| `windowRouterPssKb` | {'int': 3837} |
| `x11vncPssKb` | {'int': 3837} |
| `xfcePanelPssKb` | {'int': 3837} |
| `xfwm4PssKb` | {'int': 3837} |
| `xvfbPssKb` | {'int': 3837} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 807} |
| `kind` | {'str': 807} |
| `source` | {'str': 807} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3837 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
