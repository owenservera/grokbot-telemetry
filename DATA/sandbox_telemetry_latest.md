# sandbox_telemetry_parse — 2027-01-01 11:22:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6117308 lines=8738
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3946 |
| `process_role_sample` | 3946 |
| `store_fuse_start` | 834 |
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
| `chromeBrowserPssKb` | {'int': 3946} |
| `chromeGpuPssKb` | {'int': 3946} |
| `chromeOtherPssKb` | {'int': 3946} |
| `chromeProcesses` | {'int': 3946} |
| `chromeProfiles` | {'int': 3946} |
| `chromeRendererMaxPssKb` | {'int': 3946} |
| `chromeRendererPssKb` | {'int': 3946} |
| `chromeRenderers` | {'int': 3946} |
| `chromeTabs` | {'int': 3946} |
| `chromeTabsProbedProfiles` | {'int': 3946} |
| `chromeUtilityPssKb` | {'int': 3946} |
| `desktopPssKb` | {'int': 3946} |
| `hostPssKb` | {'int': 3946} |
| `initMode` | {'str': 3946} |
| `kind` | {'str': 3946} |
| `memAvailableKb` | {'int': 3946} |
| `memTotalKb` | {'int': 3946} |
| `memoryTuning` | {'bool': 3946} |
| `otherPssKb` | {'int': 3946} |
| `processes` | {'int': 3946} |
| `pssFallbackProcesses` | {'int': 3946} |
| `pssShmemKb` | {'int': 3946} |
| `shmemKb` | {'int': 3946} |
| `systemdProcesses` | {'int': 3946} |
| `systemdPssKb` | {'int': 3946} |
| `tmpfsDevShmKb` | {'int': 3946} |
| `tmpfsOtherKb` | {'int': 3946} |
| `tmpfsRunKb` | {'int': 3946} |
| `tmpfsRunUserKb` | {'int': 3946} |
| `tmpfsTailnetKb` | {'int': 3946} |
| `tmpfsTotalUsedKb` | {'int': 3946} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3946} |
| `boundedLogPssKb` | {'int': 3946} |
| `boxNodeOtherPssKb` | {'int': 3946} |
| `boxSystemPssKb` | {'int': 3946} |
| `cookiePersistPssKb` | {'int': 3946} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3946} |
| `desktopOtherPssKb` | {'int': 3946} |
| `egressTunnelPssKb` | {'int': 3946} |
| `execDaemonPrimaryPssKb` | {'int': 3946} |
| `execDaemonWindowProcesses` | {'int': 3946} |
| `execDaemonWindowPssKb` | {'int': 3946} |
| `exitWatchPssKb` | {'int': 3946} |
| `kind` | {'str': 3946} |
| `memoryTuning` | {'bool': 3946} |
| `memoryWatchPssKb` | {'int': 3946} |
| `picomPssKb` | {'int': 3946} |
| `playwrightServerPssKb` | {'int': 3946} |
| `playwrightWorkerPssKb` | {'int': 3946} |
| `sandHostPssKb` | {'int': 3946} |
| `sessionSyncPssKb` | {'int': 3946} |
| `storeFusePssKb` | {'int': 3946} |
| `supervisorPssKb` | {'int': 3946} |
| `systemdJournaldPssKb` | {'int': 3946} |
| `systemdOtherPssKb` | {'int': 3946} |
| `trustAnchorsPssKb` | {'int': 3946} |
| `uaGovernorPssKb` | {'int': 3946} |
| `unrecognizedNodeProcesses` | {'int': 3946} |
| `unrecognizedNodePssKb` | {'int': 3946} |
| `unrecognizedOtherPssKb` | {'int': 3946} |
| `webBotAuthPssKb` | {'int': 3946} |
| `websockifyPssKb` | {'int': 3946} |
| `windowRouterPssKb` | {'int': 3946} |
| `x11vncPssKb` | {'int': 3946} |
| `xfcePanelPssKb` | {'int': 3946} |
| `xfwm4PssKb` | {'int': 3946} |
| `xvfbPssKb` | {'int': 3946} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 834} |
| `kind` | {'str': 834} |
| `source` | {'str': 834} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3946 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
