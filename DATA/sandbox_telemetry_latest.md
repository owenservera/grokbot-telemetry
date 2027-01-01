# sandbox_telemetry_parse — 2027-01-01 01:21:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5466927 lines=7799
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3527 |
| `process_role_sample` | 3527 |
| `store_fuse_start` | 733 |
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
| `chromeBrowserPssKb` | {'int': 3527} |
| `chromeGpuPssKb` | {'int': 3527} |
| `chromeOtherPssKb` | {'int': 3527} |
| `chromeProcesses` | {'int': 3527} |
| `chromeProfiles` | {'int': 3527} |
| `chromeRendererMaxPssKb` | {'int': 3527} |
| `chromeRendererPssKb` | {'int': 3527} |
| `chromeRenderers` | {'int': 3527} |
| `chromeTabs` | {'int': 3527} |
| `chromeTabsProbedProfiles` | {'int': 3527} |
| `chromeUtilityPssKb` | {'int': 3527} |
| `desktopPssKb` | {'int': 3527} |
| `hostPssKb` | {'int': 3527} |
| `initMode` | {'str': 3527} |
| `kind` | {'str': 3527} |
| `memAvailableKb` | {'int': 3527} |
| `memTotalKb` | {'int': 3527} |
| `memoryTuning` | {'bool': 3527} |
| `otherPssKb` | {'int': 3527} |
| `processes` | {'int': 3527} |
| `pssFallbackProcesses` | {'int': 3527} |
| `pssShmemKb` | {'int': 3527} |
| `shmemKb` | {'int': 3527} |
| `systemdProcesses` | {'int': 3527} |
| `systemdPssKb` | {'int': 3527} |
| `tmpfsDevShmKb` | {'int': 3527} |
| `tmpfsOtherKb` | {'int': 3527} |
| `tmpfsRunKb` | {'int': 3527} |
| `tmpfsRunUserKb` | {'int': 3527} |
| `tmpfsTailnetKb` | {'int': 3527} |
| `tmpfsTotalUsedKb` | {'int': 3527} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3527} |
| `boundedLogPssKb` | {'int': 3527} |
| `boxNodeOtherPssKb` | {'int': 3527} |
| `boxSystemPssKb` | {'int': 3527} |
| `cookiePersistPssKb` | {'int': 3527} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3527} |
| `desktopOtherPssKb` | {'int': 3527} |
| `egressTunnelPssKb` | {'int': 3527} |
| `execDaemonPrimaryPssKb` | {'int': 3527} |
| `execDaemonWindowProcesses` | {'int': 3527} |
| `execDaemonWindowPssKb` | {'int': 3527} |
| `exitWatchPssKb` | {'int': 3527} |
| `kind` | {'str': 3527} |
| `memoryTuning` | {'bool': 3527} |
| `memoryWatchPssKb` | {'int': 3527} |
| `picomPssKb` | {'int': 3527} |
| `playwrightServerPssKb` | {'int': 3527} |
| `playwrightWorkerPssKb` | {'int': 3527} |
| `sandHostPssKb` | {'int': 3527} |
| `sessionSyncPssKb` | {'int': 3527} |
| `storeFusePssKb` | {'int': 3527} |
| `supervisorPssKb` | {'int': 3527} |
| `systemdJournaldPssKb` | {'int': 3527} |
| `systemdOtherPssKb` | {'int': 3527} |
| `trustAnchorsPssKb` | {'int': 3527} |
| `uaGovernorPssKb` | {'int': 3527} |
| `unrecognizedNodeProcesses` | {'int': 3527} |
| `unrecognizedNodePssKb` | {'int': 3527} |
| `unrecognizedOtherPssKb` | {'int': 3527} |
| `webBotAuthPssKb` | {'int': 3527} |
| `websockifyPssKb` | {'int': 3527} |
| `windowRouterPssKb` | {'int': 3527} |
| `x11vncPssKb` | {'int': 3527} |
| `xfcePanelPssKb` | {'int': 3527} |
| `xfwm4PssKb` | {'int': 3527} |
| `xvfbPssKb` | {'int': 3527} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 733} |
| `kind` | {'str': 733} |
| `source` | {'str': 733} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3527 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
