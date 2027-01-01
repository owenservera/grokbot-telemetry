# sandbox_telemetry_parse — 2027-01-01 12:07:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6157863 lines=8799
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3972 |
| `process_role_sample` | 3972 |
| `store_fuse_start` | 843 |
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
| `chromeBrowserPssKb` | {'int': 3972} |
| `chromeGpuPssKb` | {'int': 3972} |
| `chromeOtherPssKb` | {'int': 3972} |
| `chromeProcesses` | {'int': 3972} |
| `chromeProfiles` | {'int': 3972} |
| `chromeRendererMaxPssKb` | {'int': 3972} |
| `chromeRendererPssKb` | {'int': 3972} |
| `chromeRenderers` | {'int': 3972} |
| `chromeTabs` | {'int': 3972} |
| `chromeTabsProbedProfiles` | {'int': 3972} |
| `chromeUtilityPssKb` | {'int': 3972} |
| `desktopPssKb` | {'int': 3972} |
| `hostPssKb` | {'int': 3972} |
| `initMode` | {'str': 3972} |
| `kind` | {'str': 3972} |
| `memAvailableKb` | {'int': 3972} |
| `memTotalKb` | {'int': 3972} |
| `memoryTuning` | {'bool': 3972} |
| `otherPssKb` | {'int': 3972} |
| `processes` | {'int': 3972} |
| `pssFallbackProcesses` | {'int': 3972} |
| `pssShmemKb` | {'int': 3972} |
| `shmemKb` | {'int': 3972} |
| `systemdProcesses` | {'int': 3972} |
| `systemdPssKb` | {'int': 3972} |
| `tmpfsDevShmKb` | {'int': 3972} |
| `tmpfsOtherKb` | {'int': 3972} |
| `tmpfsRunKb` | {'int': 3972} |
| `tmpfsRunUserKb` | {'int': 3972} |
| `tmpfsTailnetKb` | {'int': 3972} |
| `tmpfsTotalUsedKb` | {'int': 3972} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3972} |
| `boundedLogPssKb` | {'int': 3972} |
| `boxNodeOtherPssKb` | {'int': 3972} |
| `boxSystemPssKb` | {'int': 3972} |
| `cookiePersistPssKb` | {'int': 3972} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3972} |
| `desktopOtherPssKb` | {'int': 3972} |
| `egressTunnelPssKb` | {'int': 3972} |
| `execDaemonPrimaryPssKb` | {'int': 3972} |
| `execDaemonWindowProcesses` | {'int': 3972} |
| `execDaemonWindowPssKb` | {'int': 3972} |
| `exitWatchPssKb` | {'int': 3972} |
| `kind` | {'str': 3972} |
| `memoryTuning` | {'bool': 3972} |
| `memoryWatchPssKb` | {'int': 3972} |
| `picomPssKb` | {'int': 3972} |
| `playwrightServerPssKb` | {'int': 3972} |
| `playwrightWorkerPssKb` | {'int': 3972} |
| `sandHostPssKb` | {'int': 3972} |
| `sessionSyncPssKb` | {'int': 3972} |
| `storeFusePssKb` | {'int': 3972} |
| `supervisorPssKb` | {'int': 3972} |
| `systemdJournaldPssKb` | {'int': 3972} |
| `systemdOtherPssKb` | {'int': 3972} |
| `trustAnchorsPssKb` | {'int': 3972} |
| `uaGovernorPssKb` | {'int': 3972} |
| `unrecognizedNodeProcesses` | {'int': 3972} |
| `unrecognizedNodePssKb` | {'int': 3972} |
| `unrecognizedOtherPssKb` | {'int': 3972} |
| `webBotAuthPssKb` | {'int': 3972} |
| `websockifyPssKb` | {'int': 3972} |
| `windowRouterPssKb` | {'int': 3972} |
| `x11vncPssKb` | {'int': 3972} |
| `xfcePanelPssKb` | {'int': 3972} |
| `xfwm4PssKb` | {'int': 3972} |
| `xvfbPssKb` | {'int': 3972} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 843} |
| `kind` | {'str': 843} |
| `source` | {'str': 843} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3972 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
