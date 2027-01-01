# sandbox_telemetry_parse — 2027-01-01 02:33:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5541533 lines=7908
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3575 |
| `process_role_sample` | 3575 |
| `store_fuse_start` | 746 |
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
| `chromeBrowserPssKb` | {'int': 3575} |
| `chromeGpuPssKb` | {'int': 3575} |
| `chromeOtherPssKb` | {'int': 3575} |
| `chromeProcesses` | {'int': 3575} |
| `chromeProfiles` | {'int': 3575} |
| `chromeRendererMaxPssKb` | {'int': 3575} |
| `chromeRendererPssKb` | {'int': 3575} |
| `chromeRenderers` | {'int': 3575} |
| `chromeTabs` | {'int': 3575} |
| `chromeTabsProbedProfiles` | {'int': 3575} |
| `chromeUtilityPssKb` | {'int': 3575} |
| `desktopPssKb` | {'int': 3575} |
| `hostPssKb` | {'int': 3575} |
| `initMode` | {'str': 3575} |
| `kind` | {'str': 3575} |
| `memAvailableKb` | {'int': 3575} |
| `memTotalKb` | {'int': 3575} |
| `memoryTuning` | {'bool': 3575} |
| `otherPssKb` | {'int': 3575} |
| `processes` | {'int': 3575} |
| `pssFallbackProcesses` | {'int': 3575} |
| `pssShmemKb` | {'int': 3575} |
| `shmemKb` | {'int': 3575} |
| `systemdProcesses` | {'int': 3575} |
| `systemdPssKb` | {'int': 3575} |
| `tmpfsDevShmKb` | {'int': 3575} |
| `tmpfsOtherKb` | {'int': 3575} |
| `tmpfsRunKb` | {'int': 3575} |
| `tmpfsRunUserKb` | {'int': 3575} |
| `tmpfsTailnetKb` | {'int': 3575} |
| `tmpfsTotalUsedKb` | {'int': 3575} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3575} |
| `boundedLogPssKb` | {'int': 3575} |
| `boxNodeOtherPssKb` | {'int': 3575} |
| `boxSystemPssKb` | {'int': 3575} |
| `cookiePersistPssKb` | {'int': 3575} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3575} |
| `desktopOtherPssKb` | {'int': 3575} |
| `egressTunnelPssKb` | {'int': 3575} |
| `execDaemonPrimaryPssKb` | {'int': 3575} |
| `execDaemonWindowProcesses` | {'int': 3575} |
| `execDaemonWindowPssKb` | {'int': 3575} |
| `exitWatchPssKb` | {'int': 3575} |
| `kind` | {'str': 3575} |
| `memoryTuning` | {'bool': 3575} |
| `memoryWatchPssKb` | {'int': 3575} |
| `picomPssKb` | {'int': 3575} |
| `playwrightServerPssKb` | {'int': 3575} |
| `playwrightWorkerPssKb` | {'int': 3575} |
| `sandHostPssKb` | {'int': 3575} |
| `sessionSyncPssKb` | {'int': 3575} |
| `storeFusePssKb` | {'int': 3575} |
| `supervisorPssKb` | {'int': 3575} |
| `systemdJournaldPssKb` | {'int': 3575} |
| `systemdOtherPssKb` | {'int': 3575} |
| `trustAnchorsPssKb` | {'int': 3575} |
| `uaGovernorPssKb` | {'int': 3575} |
| `unrecognizedNodeProcesses` | {'int': 3575} |
| `unrecognizedNodePssKb` | {'int': 3575} |
| `unrecognizedOtherPssKb` | {'int': 3575} |
| `webBotAuthPssKb` | {'int': 3575} |
| `websockifyPssKb` | {'int': 3575} |
| `windowRouterPssKb` | {'int': 3575} |
| `x11vncPssKb` | {'int': 3575} |
| `xfcePanelPssKb` | {'int': 3575} |
| `xfwm4PssKb` | {'int': 3575} |
| `xvfbPssKb` | {'int': 3575} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 746} |
| `kind` | {'str': 746} |
| `source` | {'str': 746} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3575 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
