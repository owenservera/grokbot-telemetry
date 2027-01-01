# sandbox_telemetry_parse — 2027-01-01 22:28:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6819997 lines=9747
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4399 |
| `process_role_sample` | 4399 |
| `store_fuse_start` | 937 |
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
| `chromeBrowserPssKb` | {'int': 4399} |
| `chromeGpuPssKb` | {'int': 4399} |
| `chromeOtherPssKb` | {'int': 4399} |
| `chromeProcesses` | {'int': 4399} |
| `chromeProfiles` | {'int': 4399} |
| `chromeRendererMaxPssKb` | {'int': 4399} |
| `chromeRendererPssKb` | {'int': 4399} |
| `chromeRenderers` | {'int': 4399} |
| `chromeTabs` | {'int': 4399} |
| `chromeTabsProbedProfiles` | {'int': 4399} |
| `chromeUtilityPssKb` | {'int': 4399} |
| `desktopPssKb` | {'int': 4399} |
| `hostPssKb` | {'int': 4399} |
| `initMode` | {'str': 4399} |
| `kind` | {'str': 4399} |
| `memAvailableKb` | {'int': 4399} |
| `memTotalKb` | {'int': 4399} |
| `memoryTuning` | {'bool': 4399} |
| `otherPssKb` | {'int': 4399} |
| `processes` | {'int': 4399} |
| `pssFallbackProcesses` | {'int': 4399} |
| `pssShmemKb` | {'int': 4399} |
| `shmemKb` | {'int': 4399} |
| `systemdProcesses` | {'int': 4399} |
| `systemdPssKb` | {'int': 4399} |
| `tmpfsDevShmKb` | {'int': 4399} |
| `tmpfsOtherKb` | {'int': 4399} |
| `tmpfsRunKb` | {'int': 4399} |
| `tmpfsRunUserKb` | {'int': 4399} |
| `tmpfsTailnetKb` | {'int': 4399} |
| `tmpfsTotalUsedKb` | {'int': 4399} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4399} |
| `boundedLogPssKb` | {'int': 4399} |
| `boxNodeOtherPssKb` | {'int': 4399} |
| `boxSystemPssKb` | {'int': 4399} |
| `cookiePersistPssKb` | {'int': 4399} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4399} |
| `desktopOtherPssKb` | {'int': 4399} |
| `egressTunnelPssKb` | {'int': 4399} |
| `execDaemonPrimaryPssKb` | {'int': 4399} |
| `execDaemonWindowProcesses` | {'int': 4399} |
| `execDaemonWindowPssKb` | {'int': 4399} |
| `exitWatchPssKb` | {'int': 4399} |
| `kind` | {'str': 4399} |
| `memoryTuning` | {'bool': 4399} |
| `memoryWatchPssKb` | {'int': 4399} |
| `picomPssKb` | {'int': 4399} |
| `playwrightServerPssKb` | {'int': 4399} |
| `playwrightWorkerPssKb` | {'int': 4399} |
| `sandHostPssKb` | {'int': 4399} |
| `sessionSyncPssKb` | {'int': 4399} |
| `storeFusePssKb` | {'int': 4399} |
| `supervisorPssKb` | {'int': 4399} |
| `systemdJournaldPssKb` | {'int': 4399} |
| `systemdOtherPssKb` | {'int': 4399} |
| `trustAnchorsPssKb` | {'int': 4399} |
| `uaGovernorPssKb` | {'int': 4399} |
| `unrecognizedNodeProcesses` | {'int': 4399} |
| `unrecognizedNodePssKb` | {'int': 4399} |
| `unrecognizedOtherPssKb` | {'int': 4399} |
| `webBotAuthPssKb` | {'int': 4399} |
| `websockifyPssKb` | {'int': 4399} |
| `windowRouterPssKb` | {'int': 4399} |
| `x11vncPssKb` | {'int': 4399} |
| `xfcePanelPssKb` | {'int': 4399} |
| `xfwm4PssKb` | {'int': 4399} |
| `xvfbPssKb` | {'int': 4399} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4399 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
