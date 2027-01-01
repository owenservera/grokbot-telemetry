# sandbox_telemetry_parse — 2027-01-01 15:03:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6339283 lines=9059
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4089 |
| `process_role_sample` | 4089 |
| `store_fuse_start` | 869 |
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
| `chromeBrowserPssKb` | {'int': 4089} |
| `chromeGpuPssKb` | {'int': 4089} |
| `chromeOtherPssKb` | {'int': 4089} |
| `chromeProcesses` | {'int': 4089} |
| `chromeProfiles` | {'int': 4089} |
| `chromeRendererMaxPssKb` | {'int': 4089} |
| `chromeRendererPssKb` | {'int': 4089} |
| `chromeRenderers` | {'int': 4089} |
| `chromeTabs` | {'int': 4089} |
| `chromeTabsProbedProfiles` | {'int': 4089} |
| `chromeUtilityPssKb` | {'int': 4089} |
| `desktopPssKb` | {'int': 4089} |
| `hostPssKb` | {'int': 4089} |
| `initMode` | {'str': 4089} |
| `kind` | {'str': 4089} |
| `memAvailableKb` | {'int': 4089} |
| `memTotalKb` | {'int': 4089} |
| `memoryTuning` | {'bool': 4089} |
| `otherPssKb` | {'int': 4089} |
| `processes` | {'int': 4089} |
| `pssFallbackProcesses` | {'int': 4089} |
| `pssShmemKb` | {'int': 4089} |
| `shmemKb` | {'int': 4089} |
| `systemdProcesses` | {'int': 4089} |
| `systemdPssKb` | {'int': 4089} |
| `tmpfsDevShmKb` | {'int': 4089} |
| `tmpfsOtherKb` | {'int': 4089} |
| `tmpfsRunKb` | {'int': 4089} |
| `tmpfsRunUserKb` | {'int': 4089} |
| `tmpfsTailnetKb` | {'int': 4089} |
| `tmpfsTotalUsedKb` | {'int': 4089} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4089} |
| `boundedLogPssKb` | {'int': 4089} |
| `boxNodeOtherPssKb` | {'int': 4089} |
| `boxSystemPssKb` | {'int': 4089} |
| `cookiePersistPssKb` | {'int': 4089} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4089} |
| `desktopOtherPssKb` | {'int': 4089} |
| `egressTunnelPssKb` | {'int': 4089} |
| `execDaemonPrimaryPssKb` | {'int': 4089} |
| `execDaemonWindowProcesses` | {'int': 4089} |
| `execDaemonWindowPssKb` | {'int': 4089} |
| `exitWatchPssKb` | {'int': 4089} |
| `kind` | {'str': 4089} |
| `memoryTuning` | {'bool': 4089} |
| `memoryWatchPssKb` | {'int': 4089} |
| `picomPssKb` | {'int': 4089} |
| `playwrightServerPssKb` | {'int': 4089} |
| `playwrightWorkerPssKb` | {'int': 4089} |
| `sandHostPssKb` | {'int': 4089} |
| `sessionSyncPssKb` | {'int': 4089} |
| `storeFusePssKb` | {'int': 4089} |
| `supervisorPssKb` | {'int': 4089} |
| `systemdJournaldPssKb` | {'int': 4089} |
| `systemdOtherPssKb` | {'int': 4089} |
| `trustAnchorsPssKb` | {'int': 4089} |
| `uaGovernorPssKb` | {'int': 4089} |
| `unrecognizedNodeProcesses` | {'int': 4089} |
| `unrecognizedNodePssKb` | {'int': 4089} |
| `unrecognizedOtherPssKb` | {'int': 4089} |
| `webBotAuthPssKb` | {'int': 4089} |
| `websockifyPssKb` | {'int': 4089} |
| `windowRouterPssKb` | {'int': 4089} |
| `x11vncPssKb` | {'int': 4089} |
| `xfcePanelPssKb` | {'int': 4089} |
| `xfwm4PssKb` | {'int': 4089} |
| `xvfbPssKb` | {'int': 4089} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 869} |
| `kind` | {'str': 869} |
| `source` | {'str': 869} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4089 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
