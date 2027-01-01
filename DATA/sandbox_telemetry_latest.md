# sandbox_telemetry_parse — 2027-01-01 23:36:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6886708 lines=9843
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4442 |
| `process_role_sample` | 4442 |
| `store_fuse_start` | 947 |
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
| `chromeBrowserPssKb` | {'int': 4442} |
| `chromeGpuPssKb` | {'int': 4442} |
| `chromeOtherPssKb` | {'int': 4442} |
| `chromeProcesses` | {'int': 4442} |
| `chromeProfiles` | {'int': 4442} |
| `chromeRendererMaxPssKb` | {'int': 4442} |
| `chromeRendererPssKb` | {'int': 4442} |
| `chromeRenderers` | {'int': 4442} |
| `chromeTabs` | {'int': 4442} |
| `chromeTabsProbedProfiles` | {'int': 4442} |
| `chromeUtilityPssKb` | {'int': 4442} |
| `desktopPssKb` | {'int': 4442} |
| `hostPssKb` | {'int': 4442} |
| `initMode` | {'str': 4442} |
| `kind` | {'str': 4442} |
| `memAvailableKb` | {'int': 4442} |
| `memTotalKb` | {'int': 4442} |
| `memoryTuning` | {'bool': 4442} |
| `otherPssKb` | {'int': 4442} |
| `processes` | {'int': 4442} |
| `pssFallbackProcesses` | {'int': 4442} |
| `pssShmemKb` | {'int': 4442} |
| `shmemKb` | {'int': 4442} |
| `systemdProcesses` | {'int': 4442} |
| `systemdPssKb` | {'int': 4442} |
| `tmpfsDevShmKb` | {'int': 4442} |
| `tmpfsOtherKb` | {'int': 4442} |
| `tmpfsRunKb` | {'int': 4442} |
| `tmpfsRunUserKb` | {'int': 4442} |
| `tmpfsTailnetKb` | {'int': 4442} |
| `tmpfsTotalUsedKb` | {'int': 4442} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4442} |
| `boundedLogPssKb` | {'int': 4442} |
| `boxNodeOtherPssKb` | {'int': 4442} |
| `boxSystemPssKb` | {'int': 4442} |
| `cookiePersistPssKb` | {'int': 4442} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4442} |
| `desktopOtherPssKb` | {'int': 4442} |
| `egressTunnelPssKb` | {'int': 4442} |
| `execDaemonPrimaryPssKb` | {'int': 4442} |
| `execDaemonWindowProcesses` | {'int': 4442} |
| `execDaemonWindowPssKb` | {'int': 4442} |
| `exitWatchPssKb` | {'int': 4442} |
| `kind` | {'str': 4442} |
| `memoryTuning` | {'bool': 4442} |
| `memoryWatchPssKb` | {'int': 4442} |
| `picomPssKb` | {'int': 4442} |
| `playwrightServerPssKb` | {'int': 4442} |
| `playwrightWorkerPssKb` | {'int': 4442} |
| `sandHostPssKb` | {'int': 4442} |
| `sessionSyncPssKb` | {'int': 4442} |
| `storeFusePssKb` | {'int': 4442} |
| `supervisorPssKb` | {'int': 4442} |
| `systemdJournaldPssKb` | {'int': 4442} |
| `systemdOtherPssKb` | {'int': 4442} |
| `trustAnchorsPssKb` | {'int': 4442} |
| `uaGovernorPssKb` | {'int': 4442} |
| `unrecognizedNodeProcesses` | {'int': 4442} |
| `unrecognizedNodePssKb` | {'int': 4442} |
| `unrecognizedOtherPssKb` | {'int': 4442} |
| `webBotAuthPssKb` | {'int': 4442} |
| `websockifyPssKb` | {'int': 4442} |
| `windowRouterPssKb` | {'int': 4442} |
| `x11vncPssKb` | {'int': 4442} |
| `xfcePanelPssKb` | {'int': 4442} |
| `xfwm4PssKb` | {'int': 4442} |
| `xvfbPssKb` | {'int': 4442} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 947} |
| `kind` | {'str': 947} |
| `source` | {'str': 947} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4442 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
