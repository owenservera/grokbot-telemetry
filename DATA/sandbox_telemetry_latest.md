# sandbox_telemetry_parse — 2027-01-01 03:11:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5586459 lines=7972
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3604 |
| `process_role_sample` | 3604 |
| `store_fuse_start` | 752 |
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
| `chromeBrowserPssKb` | {'int': 3604} |
| `chromeGpuPssKb` | {'int': 3604} |
| `chromeOtherPssKb` | {'int': 3604} |
| `chromeProcesses` | {'int': 3604} |
| `chromeProfiles` | {'int': 3604} |
| `chromeRendererMaxPssKb` | {'int': 3604} |
| `chromeRendererPssKb` | {'int': 3604} |
| `chromeRenderers` | {'int': 3604} |
| `chromeTabs` | {'int': 3604} |
| `chromeTabsProbedProfiles` | {'int': 3604} |
| `chromeUtilityPssKb` | {'int': 3604} |
| `desktopPssKb` | {'int': 3604} |
| `hostPssKb` | {'int': 3604} |
| `initMode` | {'str': 3604} |
| `kind` | {'str': 3604} |
| `memAvailableKb` | {'int': 3604} |
| `memTotalKb` | {'int': 3604} |
| `memoryTuning` | {'bool': 3604} |
| `otherPssKb` | {'int': 3604} |
| `processes` | {'int': 3604} |
| `pssFallbackProcesses` | {'int': 3604} |
| `pssShmemKb` | {'int': 3604} |
| `shmemKb` | {'int': 3604} |
| `systemdProcesses` | {'int': 3604} |
| `systemdPssKb` | {'int': 3604} |
| `tmpfsDevShmKb` | {'int': 3604} |
| `tmpfsOtherKb` | {'int': 3604} |
| `tmpfsRunKb` | {'int': 3604} |
| `tmpfsRunUserKb` | {'int': 3604} |
| `tmpfsTailnetKb` | {'int': 3604} |
| `tmpfsTotalUsedKb` | {'int': 3604} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3604} |
| `boundedLogPssKb` | {'int': 3604} |
| `boxNodeOtherPssKb` | {'int': 3604} |
| `boxSystemPssKb` | {'int': 3604} |
| `cookiePersistPssKb` | {'int': 3604} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3604} |
| `desktopOtherPssKb` | {'int': 3604} |
| `egressTunnelPssKb` | {'int': 3604} |
| `execDaemonPrimaryPssKb` | {'int': 3604} |
| `execDaemonWindowProcesses` | {'int': 3604} |
| `execDaemonWindowPssKb` | {'int': 3604} |
| `exitWatchPssKb` | {'int': 3604} |
| `kind` | {'str': 3604} |
| `memoryTuning` | {'bool': 3604} |
| `memoryWatchPssKb` | {'int': 3604} |
| `picomPssKb` | {'int': 3604} |
| `playwrightServerPssKb` | {'int': 3604} |
| `playwrightWorkerPssKb` | {'int': 3604} |
| `sandHostPssKb` | {'int': 3604} |
| `sessionSyncPssKb` | {'int': 3604} |
| `storeFusePssKb` | {'int': 3604} |
| `supervisorPssKb` | {'int': 3604} |
| `systemdJournaldPssKb` | {'int': 3604} |
| `systemdOtherPssKb` | {'int': 3604} |
| `trustAnchorsPssKb` | {'int': 3604} |
| `uaGovernorPssKb` | {'int': 3604} |
| `unrecognizedNodeProcesses` | {'int': 3604} |
| `unrecognizedNodePssKb` | {'int': 3604} |
| `unrecognizedOtherPssKb` | {'int': 3604} |
| `webBotAuthPssKb` | {'int': 3604} |
| `websockifyPssKb` | {'int': 3604} |
| `windowRouterPssKb` | {'int': 3604} |
| `x11vncPssKb` | {'int': 3604} |
| `xfcePanelPssKb` | {'int': 3604} |
| `xfwm4PssKb` | {'int': 3604} |
| `xvfbPssKb` | {'int': 3604} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 752} |
| `kind` | {'str': 752} |
| `source` | {'str': 752} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3604 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
