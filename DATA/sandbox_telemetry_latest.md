# sandbox_telemetry_parse — 2027-01-01 17:26:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6503361 lines=9290
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4195 |
| `process_role_sample` | 4195 |
| `store_fuse_start` | 888 |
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
| `chromeBrowserPssKb` | {'int': 4195} |
| `chromeGpuPssKb` | {'int': 4195} |
| `chromeOtherPssKb` | {'int': 4195} |
| `chromeProcesses` | {'int': 4195} |
| `chromeProfiles` | {'int': 4195} |
| `chromeRendererMaxPssKb` | {'int': 4195} |
| `chromeRendererPssKb` | {'int': 4195} |
| `chromeRenderers` | {'int': 4195} |
| `chromeTabs` | {'int': 4195} |
| `chromeTabsProbedProfiles` | {'int': 4195} |
| `chromeUtilityPssKb` | {'int': 4195} |
| `desktopPssKb` | {'int': 4195} |
| `hostPssKb` | {'int': 4195} |
| `initMode` | {'str': 4195} |
| `kind` | {'str': 4195} |
| `memAvailableKb` | {'int': 4195} |
| `memTotalKb` | {'int': 4195} |
| `memoryTuning` | {'bool': 4195} |
| `otherPssKb` | {'int': 4195} |
| `processes` | {'int': 4195} |
| `pssFallbackProcesses` | {'int': 4195} |
| `pssShmemKb` | {'int': 4195} |
| `shmemKb` | {'int': 4195} |
| `systemdProcesses` | {'int': 4195} |
| `systemdPssKb` | {'int': 4195} |
| `tmpfsDevShmKb` | {'int': 4195} |
| `tmpfsOtherKb` | {'int': 4195} |
| `tmpfsRunKb` | {'int': 4195} |
| `tmpfsRunUserKb` | {'int': 4195} |
| `tmpfsTailnetKb` | {'int': 4195} |
| `tmpfsTotalUsedKb` | {'int': 4195} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4195} |
| `boundedLogPssKb` | {'int': 4195} |
| `boxNodeOtherPssKb` | {'int': 4195} |
| `boxSystemPssKb` | {'int': 4195} |
| `cookiePersistPssKb` | {'int': 4195} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4195} |
| `desktopOtherPssKb` | {'int': 4195} |
| `egressTunnelPssKb` | {'int': 4195} |
| `execDaemonPrimaryPssKb` | {'int': 4195} |
| `execDaemonWindowProcesses` | {'int': 4195} |
| `execDaemonWindowPssKb` | {'int': 4195} |
| `exitWatchPssKb` | {'int': 4195} |
| `kind` | {'str': 4195} |
| `memoryTuning` | {'bool': 4195} |
| `memoryWatchPssKb` | {'int': 4195} |
| `picomPssKb` | {'int': 4195} |
| `playwrightServerPssKb` | {'int': 4195} |
| `playwrightWorkerPssKb` | {'int': 4195} |
| `sandHostPssKb` | {'int': 4195} |
| `sessionSyncPssKb` | {'int': 4195} |
| `storeFusePssKb` | {'int': 4195} |
| `supervisorPssKb` | {'int': 4195} |
| `systemdJournaldPssKb` | {'int': 4195} |
| `systemdOtherPssKb` | {'int': 4195} |
| `trustAnchorsPssKb` | {'int': 4195} |
| `uaGovernorPssKb` | {'int': 4195} |
| `unrecognizedNodeProcesses` | {'int': 4195} |
| `unrecognizedNodePssKb` | {'int': 4195} |
| `unrecognizedOtherPssKb` | {'int': 4195} |
| `webBotAuthPssKb` | {'int': 4195} |
| `websockifyPssKb` | {'int': 4195} |
| `windowRouterPssKb` | {'int': 4195} |
| `x11vncPssKb` | {'int': 4195} |
| `xfcePanelPssKb` | {'int': 4195} |
| `xfwm4PssKb` | {'int': 4195} |
| `xvfbPssKb` | {'int': 4195} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 888} |
| `kind` | {'str': 888} |
| `source` | {'str': 888} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4195 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
