# sandbox_telemetry_parse — 2027-01-01 03:44:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5622067 lines=8022
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3627 |
| `process_role_sample` | 3627 |
| `store_fuse_start` | 756 |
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
| `chromeBrowserPssKb` | {'int': 3627} |
| `chromeGpuPssKb` | {'int': 3627} |
| `chromeOtherPssKb` | {'int': 3627} |
| `chromeProcesses` | {'int': 3627} |
| `chromeProfiles` | {'int': 3627} |
| `chromeRendererMaxPssKb` | {'int': 3627} |
| `chromeRendererPssKb` | {'int': 3627} |
| `chromeRenderers` | {'int': 3627} |
| `chromeTabs` | {'int': 3627} |
| `chromeTabsProbedProfiles` | {'int': 3627} |
| `chromeUtilityPssKb` | {'int': 3627} |
| `desktopPssKb` | {'int': 3627} |
| `hostPssKb` | {'int': 3627} |
| `initMode` | {'str': 3627} |
| `kind` | {'str': 3627} |
| `memAvailableKb` | {'int': 3627} |
| `memTotalKb` | {'int': 3627} |
| `memoryTuning` | {'bool': 3627} |
| `otherPssKb` | {'int': 3627} |
| `processes` | {'int': 3627} |
| `pssFallbackProcesses` | {'int': 3627} |
| `pssShmemKb` | {'int': 3627} |
| `shmemKb` | {'int': 3627} |
| `systemdProcesses` | {'int': 3627} |
| `systemdPssKb` | {'int': 3627} |
| `tmpfsDevShmKb` | {'int': 3627} |
| `tmpfsOtherKb` | {'int': 3627} |
| `tmpfsRunKb` | {'int': 3627} |
| `tmpfsRunUserKb` | {'int': 3627} |
| `tmpfsTailnetKb` | {'int': 3627} |
| `tmpfsTotalUsedKb` | {'int': 3627} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3627} |
| `boundedLogPssKb` | {'int': 3627} |
| `boxNodeOtherPssKb` | {'int': 3627} |
| `boxSystemPssKb` | {'int': 3627} |
| `cookiePersistPssKb` | {'int': 3627} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3627} |
| `desktopOtherPssKb` | {'int': 3627} |
| `egressTunnelPssKb` | {'int': 3627} |
| `execDaemonPrimaryPssKb` | {'int': 3627} |
| `execDaemonWindowProcesses` | {'int': 3627} |
| `execDaemonWindowPssKb` | {'int': 3627} |
| `exitWatchPssKb` | {'int': 3627} |
| `kind` | {'str': 3627} |
| `memoryTuning` | {'bool': 3627} |
| `memoryWatchPssKb` | {'int': 3627} |
| `picomPssKb` | {'int': 3627} |
| `playwrightServerPssKb` | {'int': 3627} |
| `playwrightWorkerPssKb` | {'int': 3627} |
| `sandHostPssKb` | {'int': 3627} |
| `sessionSyncPssKb` | {'int': 3627} |
| `storeFusePssKb` | {'int': 3627} |
| `supervisorPssKb` | {'int': 3627} |
| `systemdJournaldPssKb` | {'int': 3627} |
| `systemdOtherPssKb` | {'int': 3627} |
| `trustAnchorsPssKb` | {'int': 3627} |
| `uaGovernorPssKb` | {'int': 3627} |
| `unrecognizedNodeProcesses` | {'int': 3627} |
| `unrecognizedNodePssKb` | {'int': 3627} |
| `unrecognizedOtherPssKb` | {'int': 3627} |
| `webBotAuthPssKb` | {'int': 3627} |
| `websockifyPssKb` | {'int': 3627} |
| `windowRouterPssKb` | {'int': 3627} |
| `x11vncPssKb` | {'int': 3627} |
| `xfcePanelPssKb` | {'int': 3627} |
| `xfwm4PssKb` | {'int': 3627} |
| `xvfbPssKb` | {'int': 3627} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 756} |
| `kind` | {'str': 756} |
| `source` | {'str': 756} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3627 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
