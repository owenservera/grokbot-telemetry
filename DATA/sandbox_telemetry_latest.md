# sandbox_telemetry_parse — 2027-01-01 21:55:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6787250 lines=9698
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4378 |
| `process_role_sample` | 4378 |
| `store_fuse_start` | 930 |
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
| `chromeBrowserPssKb` | {'int': 4378} |
| `chromeGpuPssKb` | {'int': 4378} |
| `chromeOtherPssKb` | {'int': 4378} |
| `chromeProcesses` | {'int': 4378} |
| `chromeProfiles` | {'int': 4378} |
| `chromeRendererMaxPssKb` | {'int': 4378} |
| `chromeRendererPssKb` | {'int': 4378} |
| `chromeRenderers` | {'int': 4378} |
| `chromeTabs` | {'int': 4378} |
| `chromeTabsProbedProfiles` | {'int': 4378} |
| `chromeUtilityPssKb` | {'int': 4378} |
| `desktopPssKb` | {'int': 4378} |
| `hostPssKb` | {'int': 4378} |
| `initMode` | {'str': 4378} |
| `kind` | {'str': 4378} |
| `memAvailableKb` | {'int': 4378} |
| `memTotalKb` | {'int': 4378} |
| `memoryTuning` | {'bool': 4378} |
| `otherPssKb` | {'int': 4378} |
| `processes` | {'int': 4378} |
| `pssFallbackProcesses` | {'int': 4378} |
| `pssShmemKb` | {'int': 4378} |
| `shmemKb` | {'int': 4378} |
| `systemdProcesses` | {'int': 4378} |
| `systemdPssKb` | {'int': 4378} |
| `tmpfsDevShmKb` | {'int': 4378} |
| `tmpfsOtherKb` | {'int': 4378} |
| `tmpfsRunKb` | {'int': 4378} |
| `tmpfsRunUserKb` | {'int': 4378} |
| `tmpfsTailnetKb` | {'int': 4378} |
| `tmpfsTotalUsedKb` | {'int': 4378} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4378} |
| `boundedLogPssKb` | {'int': 4378} |
| `boxNodeOtherPssKb` | {'int': 4378} |
| `boxSystemPssKb` | {'int': 4378} |
| `cookiePersistPssKb` | {'int': 4378} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4378} |
| `desktopOtherPssKb` | {'int': 4378} |
| `egressTunnelPssKb` | {'int': 4378} |
| `execDaemonPrimaryPssKb` | {'int': 4378} |
| `execDaemonWindowProcesses` | {'int': 4378} |
| `execDaemonWindowPssKb` | {'int': 4378} |
| `exitWatchPssKb` | {'int': 4378} |
| `kind` | {'str': 4378} |
| `memoryTuning` | {'bool': 4378} |
| `memoryWatchPssKb` | {'int': 4378} |
| `picomPssKb` | {'int': 4378} |
| `playwrightServerPssKb` | {'int': 4378} |
| `playwrightWorkerPssKb` | {'int': 4378} |
| `sandHostPssKb` | {'int': 4378} |
| `sessionSyncPssKb` | {'int': 4378} |
| `storeFusePssKb` | {'int': 4378} |
| `supervisorPssKb` | {'int': 4378} |
| `systemdJournaldPssKb` | {'int': 4378} |
| `systemdOtherPssKb` | {'int': 4378} |
| `trustAnchorsPssKb` | {'int': 4378} |
| `uaGovernorPssKb` | {'int': 4378} |
| `unrecognizedNodeProcesses` | {'int': 4378} |
| `unrecognizedNodePssKb` | {'int': 4378} |
| `unrecognizedOtherPssKb` | {'int': 4378} |
| `webBotAuthPssKb` | {'int': 4378} |
| `websockifyPssKb` | {'int': 4378} |
| `windowRouterPssKb` | {'int': 4378} |
| `x11vncPssKb` | {'int': 4378} |
| `xfcePanelPssKb` | {'int': 4378} |
| `xfwm4PssKb` | {'int': 4378} |
| `xvfbPssKb` | {'int': 4378} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 930} |
| `kind` | {'str': 930} |
| `source` | {'str': 930} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4378 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
