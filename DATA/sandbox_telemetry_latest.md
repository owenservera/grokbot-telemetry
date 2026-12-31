# sandbox_telemetry_parse — 2027-01-01 00:38:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5429597 lines=7744
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3503 |
| `process_role_sample` | 3503 |
| `store_fuse_start` | 726 |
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
| `chromeBrowserPssKb` | {'int': 3503} |
| `chromeGpuPssKb` | {'int': 3503} |
| `chromeOtherPssKb` | {'int': 3503} |
| `chromeProcesses` | {'int': 3503} |
| `chromeProfiles` | {'int': 3503} |
| `chromeRendererMaxPssKb` | {'int': 3503} |
| `chromeRendererPssKb` | {'int': 3503} |
| `chromeRenderers` | {'int': 3503} |
| `chromeTabs` | {'int': 3503} |
| `chromeTabsProbedProfiles` | {'int': 3503} |
| `chromeUtilityPssKb` | {'int': 3503} |
| `desktopPssKb` | {'int': 3503} |
| `hostPssKb` | {'int': 3503} |
| `initMode` | {'str': 3503} |
| `kind` | {'str': 3503} |
| `memAvailableKb` | {'int': 3503} |
| `memTotalKb` | {'int': 3503} |
| `memoryTuning` | {'bool': 3503} |
| `otherPssKb` | {'int': 3503} |
| `processes` | {'int': 3503} |
| `pssFallbackProcesses` | {'int': 3503} |
| `pssShmemKb` | {'int': 3503} |
| `shmemKb` | {'int': 3503} |
| `systemdProcesses` | {'int': 3503} |
| `systemdPssKb` | {'int': 3503} |
| `tmpfsDevShmKb` | {'int': 3503} |
| `tmpfsOtherKb` | {'int': 3503} |
| `tmpfsRunKb` | {'int': 3503} |
| `tmpfsRunUserKb` | {'int': 3503} |
| `tmpfsTailnetKb` | {'int': 3503} |
| `tmpfsTotalUsedKb` | {'int': 3503} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3503} |
| `boundedLogPssKb` | {'int': 3503} |
| `boxNodeOtherPssKb` | {'int': 3503} |
| `boxSystemPssKb` | {'int': 3503} |
| `cookiePersistPssKb` | {'int': 3503} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3503} |
| `desktopOtherPssKb` | {'int': 3503} |
| `egressTunnelPssKb` | {'int': 3503} |
| `execDaemonPrimaryPssKb` | {'int': 3503} |
| `execDaemonWindowProcesses` | {'int': 3503} |
| `execDaemonWindowPssKb` | {'int': 3503} |
| `exitWatchPssKb` | {'int': 3503} |
| `kind` | {'str': 3503} |
| `memoryTuning` | {'bool': 3503} |
| `memoryWatchPssKb` | {'int': 3503} |
| `picomPssKb` | {'int': 3503} |
| `playwrightServerPssKb` | {'int': 3503} |
| `playwrightWorkerPssKb` | {'int': 3503} |
| `sandHostPssKb` | {'int': 3503} |
| `sessionSyncPssKb` | {'int': 3503} |
| `storeFusePssKb` | {'int': 3503} |
| `supervisorPssKb` | {'int': 3503} |
| `systemdJournaldPssKb` | {'int': 3503} |
| `systemdOtherPssKb` | {'int': 3503} |
| `trustAnchorsPssKb` | {'int': 3503} |
| `uaGovernorPssKb` | {'int': 3503} |
| `unrecognizedNodeProcesses` | {'int': 3503} |
| `unrecognizedNodePssKb` | {'int': 3503} |
| `unrecognizedOtherPssKb` | {'int': 3503} |
| `webBotAuthPssKb` | {'int': 3503} |
| `websockifyPssKb` | {'int': 3503} |
| `windowRouterPssKb` | {'int': 3503} |
| `x11vncPssKb` | {'int': 3503} |
| `xfcePanelPssKb` | {'int': 3503} |
| `xfwm4PssKb` | {'int': 3503} |
| `xvfbPssKb` | {'int': 3503} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 726} |
| `kind` | {'str': 726} |
| `source` | {'str': 726} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3503 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
