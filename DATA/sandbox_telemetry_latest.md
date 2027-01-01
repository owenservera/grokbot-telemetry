# sandbox_telemetry_parse — 2027-01-01 16:15:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6428850 lines=9183
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4147 |
| `process_role_sample` | 4147 |
| `store_fuse_start` | 877 |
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
| `chromeBrowserPssKb` | {'int': 4147} |
| `chromeGpuPssKb` | {'int': 4147} |
| `chromeOtherPssKb` | {'int': 4147} |
| `chromeProcesses` | {'int': 4147} |
| `chromeProfiles` | {'int': 4147} |
| `chromeRendererMaxPssKb` | {'int': 4147} |
| `chromeRendererPssKb` | {'int': 4147} |
| `chromeRenderers` | {'int': 4147} |
| `chromeTabs` | {'int': 4147} |
| `chromeTabsProbedProfiles` | {'int': 4147} |
| `chromeUtilityPssKb` | {'int': 4147} |
| `desktopPssKb` | {'int': 4147} |
| `hostPssKb` | {'int': 4147} |
| `initMode` | {'str': 4147} |
| `kind` | {'str': 4147} |
| `memAvailableKb` | {'int': 4147} |
| `memTotalKb` | {'int': 4147} |
| `memoryTuning` | {'bool': 4147} |
| `otherPssKb` | {'int': 4147} |
| `processes` | {'int': 4147} |
| `pssFallbackProcesses` | {'int': 4147} |
| `pssShmemKb` | {'int': 4147} |
| `shmemKb` | {'int': 4147} |
| `systemdProcesses` | {'int': 4147} |
| `systemdPssKb` | {'int': 4147} |
| `tmpfsDevShmKb` | {'int': 4147} |
| `tmpfsOtherKb` | {'int': 4147} |
| `tmpfsRunKb` | {'int': 4147} |
| `tmpfsRunUserKb` | {'int': 4147} |
| `tmpfsTailnetKb` | {'int': 4147} |
| `tmpfsTotalUsedKb` | {'int': 4147} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4147} |
| `boundedLogPssKb` | {'int': 4147} |
| `boxNodeOtherPssKb` | {'int': 4147} |
| `boxSystemPssKb` | {'int': 4147} |
| `cookiePersistPssKb` | {'int': 4147} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4147} |
| `desktopOtherPssKb` | {'int': 4147} |
| `egressTunnelPssKb` | {'int': 4147} |
| `execDaemonPrimaryPssKb` | {'int': 4147} |
| `execDaemonWindowProcesses` | {'int': 4147} |
| `execDaemonWindowPssKb` | {'int': 4147} |
| `exitWatchPssKb` | {'int': 4147} |
| `kind` | {'str': 4147} |
| `memoryTuning` | {'bool': 4147} |
| `memoryWatchPssKb` | {'int': 4147} |
| `picomPssKb` | {'int': 4147} |
| `playwrightServerPssKb` | {'int': 4147} |
| `playwrightWorkerPssKb` | {'int': 4147} |
| `sandHostPssKb` | {'int': 4147} |
| `sessionSyncPssKb` | {'int': 4147} |
| `storeFusePssKb` | {'int': 4147} |
| `supervisorPssKb` | {'int': 4147} |
| `systemdJournaldPssKb` | {'int': 4147} |
| `systemdOtherPssKb` | {'int': 4147} |
| `trustAnchorsPssKb` | {'int': 4147} |
| `uaGovernorPssKb` | {'int': 4147} |
| `unrecognizedNodeProcesses` | {'int': 4147} |
| `unrecognizedNodePssKb` | {'int': 4147} |
| `unrecognizedOtherPssKb` | {'int': 4147} |
| `webBotAuthPssKb` | {'int': 4147} |
| `websockifyPssKb` | {'int': 4147} |
| `windowRouterPssKb` | {'int': 4147} |
| `x11vncPssKb` | {'int': 4147} |
| `xfcePanelPssKb` | {'int': 4147} |
| `xfwm4PssKb` | {'int': 4147} |
| `xvfbPssKb` | {'int': 4147} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 877} |
| `kind` | {'str': 877} |
| `source` | {'str': 877} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4147 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
