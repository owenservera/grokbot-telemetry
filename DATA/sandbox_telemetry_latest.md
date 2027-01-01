# sandbox_telemetry_parse — 2027-01-01 08:43:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5951159 lines=8497
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3839 |
| `process_role_sample` | 3839 |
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
| `chromeBrowserPssKb` | {'int': 3839} |
| `chromeGpuPssKb` | {'int': 3839} |
| `chromeOtherPssKb` | {'int': 3839} |
| `chromeProcesses` | {'int': 3839} |
| `chromeProfiles` | {'int': 3839} |
| `chromeRendererMaxPssKb` | {'int': 3839} |
| `chromeRendererPssKb` | {'int': 3839} |
| `chromeRenderers` | {'int': 3839} |
| `chromeTabs` | {'int': 3839} |
| `chromeTabsProbedProfiles` | {'int': 3839} |
| `chromeUtilityPssKb` | {'int': 3839} |
| `desktopPssKb` | {'int': 3839} |
| `hostPssKb` | {'int': 3839} |
| `initMode` | {'str': 3839} |
| `kind` | {'str': 3839} |
| `memAvailableKb` | {'int': 3839} |
| `memTotalKb` | {'int': 3839} |
| `memoryTuning` | {'bool': 3839} |
| `otherPssKb` | {'int': 3839} |
| `processes` | {'int': 3839} |
| `pssFallbackProcesses` | {'int': 3839} |
| `pssShmemKb` | {'int': 3839} |
| `shmemKb` | {'int': 3839} |
| `systemdProcesses` | {'int': 3839} |
| `systemdPssKb` | {'int': 3839} |
| `tmpfsDevShmKb` | {'int': 3839} |
| `tmpfsOtherKb` | {'int': 3839} |
| `tmpfsRunKb` | {'int': 3839} |
| `tmpfsRunUserKb` | {'int': 3839} |
| `tmpfsTailnetKb` | {'int': 3839} |
| `tmpfsTotalUsedKb` | {'int': 3839} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3839} |
| `boundedLogPssKb` | {'int': 3839} |
| `boxNodeOtherPssKb` | {'int': 3839} |
| `boxSystemPssKb` | {'int': 3839} |
| `cookiePersistPssKb` | {'int': 3839} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3839} |
| `desktopOtherPssKb` | {'int': 3839} |
| `egressTunnelPssKb` | {'int': 3839} |
| `execDaemonPrimaryPssKb` | {'int': 3839} |
| `execDaemonWindowProcesses` | {'int': 3839} |
| `execDaemonWindowPssKb` | {'int': 3839} |
| `exitWatchPssKb` | {'int': 3839} |
| `kind` | {'str': 3839} |
| `memoryTuning` | {'bool': 3839} |
| `memoryWatchPssKb` | {'int': 3839} |
| `picomPssKb` | {'int': 3839} |
| `playwrightServerPssKb` | {'int': 3839} |
| `playwrightWorkerPssKb` | {'int': 3839} |
| `sandHostPssKb` | {'int': 3839} |
| `sessionSyncPssKb` | {'int': 3839} |
| `storeFusePssKb` | {'int': 3839} |
| `supervisorPssKb` | {'int': 3839} |
| `systemdJournaldPssKb` | {'int': 3839} |
| `systemdOtherPssKb` | {'int': 3839} |
| `trustAnchorsPssKb` | {'int': 3839} |
| `uaGovernorPssKb` | {'int': 3839} |
| `unrecognizedNodeProcesses` | {'int': 3839} |
| `unrecognizedNodePssKb` | {'int': 3839} |
| `unrecognizedOtherPssKb` | {'int': 3839} |
| `webBotAuthPssKb` | {'int': 3839} |
| `websockifyPssKb` | {'int': 3839} |
| `windowRouterPssKb` | {'int': 3839} |
| `x11vncPssKb` | {'int': 3839} |
| `xfcePanelPssKb` | {'int': 3839} |
| `xfwm4PssKb` | {'int': 3839} |
| `xvfbPssKb` | {'int': 3839} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 807} |
| `kind` | {'str': 807} |
| `source` | {'str': 807} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3839 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
