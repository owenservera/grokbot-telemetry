# sandbox_telemetry_parse — 2027-01-01 03:39:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5614392 lines=8012
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3622 |
| `process_role_sample` | 3622 |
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
| `chromeBrowserPssKb` | {'int': 3622} |
| `chromeGpuPssKb` | {'int': 3622} |
| `chromeOtherPssKb` | {'int': 3622} |
| `chromeProcesses` | {'int': 3622} |
| `chromeProfiles` | {'int': 3622} |
| `chromeRendererMaxPssKb` | {'int': 3622} |
| `chromeRendererPssKb` | {'int': 3622} |
| `chromeRenderers` | {'int': 3622} |
| `chromeTabs` | {'int': 3622} |
| `chromeTabsProbedProfiles` | {'int': 3622} |
| `chromeUtilityPssKb` | {'int': 3622} |
| `desktopPssKb` | {'int': 3622} |
| `hostPssKb` | {'int': 3622} |
| `initMode` | {'str': 3622} |
| `kind` | {'str': 3622} |
| `memAvailableKb` | {'int': 3622} |
| `memTotalKb` | {'int': 3622} |
| `memoryTuning` | {'bool': 3622} |
| `otherPssKb` | {'int': 3622} |
| `processes` | {'int': 3622} |
| `pssFallbackProcesses` | {'int': 3622} |
| `pssShmemKb` | {'int': 3622} |
| `shmemKb` | {'int': 3622} |
| `systemdProcesses` | {'int': 3622} |
| `systemdPssKb` | {'int': 3622} |
| `tmpfsDevShmKb` | {'int': 3622} |
| `tmpfsOtherKb` | {'int': 3622} |
| `tmpfsRunKb` | {'int': 3622} |
| `tmpfsRunUserKb` | {'int': 3622} |
| `tmpfsTailnetKb` | {'int': 3622} |
| `tmpfsTotalUsedKb` | {'int': 3622} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3622} |
| `boundedLogPssKb` | {'int': 3622} |
| `boxNodeOtherPssKb` | {'int': 3622} |
| `boxSystemPssKb` | {'int': 3622} |
| `cookiePersistPssKb` | {'int': 3622} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3622} |
| `desktopOtherPssKb` | {'int': 3622} |
| `egressTunnelPssKb` | {'int': 3622} |
| `execDaemonPrimaryPssKb` | {'int': 3622} |
| `execDaemonWindowProcesses` | {'int': 3622} |
| `execDaemonWindowPssKb` | {'int': 3622} |
| `exitWatchPssKb` | {'int': 3622} |
| `kind` | {'str': 3622} |
| `memoryTuning` | {'bool': 3622} |
| `memoryWatchPssKb` | {'int': 3622} |
| `picomPssKb` | {'int': 3622} |
| `playwrightServerPssKb` | {'int': 3622} |
| `playwrightWorkerPssKb` | {'int': 3622} |
| `sandHostPssKb` | {'int': 3622} |
| `sessionSyncPssKb` | {'int': 3622} |
| `storeFusePssKb` | {'int': 3622} |
| `supervisorPssKb` | {'int': 3622} |
| `systemdJournaldPssKb` | {'int': 3622} |
| `systemdOtherPssKb` | {'int': 3622} |
| `trustAnchorsPssKb` | {'int': 3622} |
| `uaGovernorPssKb` | {'int': 3622} |
| `unrecognizedNodeProcesses` | {'int': 3622} |
| `unrecognizedNodePssKb` | {'int': 3622} |
| `unrecognizedOtherPssKb` | {'int': 3622} |
| `webBotAuthPssKb` | {'int': 3622} |
| `websockifyPssKb` | {'int': 3622} |
| `windowRouterPssKb` | {'int': 3622} |
| `x11vncPssKb` | {'int': 3622} |
| `xfcePanelPssKb` | {'int': 3622} |
| `xfwm4PssKb` | {'int': 3622} |
| `xvfbPssKb` | {'int': 3622} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 756} |
| `kind` | {'str': 756} |
| `source` | {'str': 756} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3622 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
