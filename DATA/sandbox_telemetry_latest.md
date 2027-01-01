# sandbox_telemetry_parse — 2027-01-01 20:44:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6705479 lines=9586
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4325 |
| `process_role_sample` | 4325 |
| `store_fuse_start` | 924 |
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
| `chromeBrowserPssKb` | {'int': 4325} |
| `chromeGpuPssKb` | {'int': 4325} |
| `chromeOtherPssKb` | {'int': 4325} |
| `chromeProcesses` | {'int': 4325} |
| `chromeProfiles` | {'int': 4325} |
| `chromeRendererMaxPssKb` | {'int': 4325} |
| `chromeRendererPssKb` | {'int': 4325} |
| `chromeRenderers` | {'int': 4325} |
| `chromeTabs` | {'int': 4325} |
| `chromeTabsProbedProfiles` | {'int': 4325} |
| `chromeUtilityPssKb` | {'int': 4325} |
| `desktopPssKb` | {'int': 4325} |
| `hostPssKb` | {'int': 4325} |
| `initMode` | {'str': 4325} |
| `kind` | {'str': 4325} |
| `memAvailableKb` | {'int': 4325} |
| `memTotalKb` | {'int': 4325} |
| `memoryTuning` | {'bool': 4325} |
| `otherPssKb` | {'int': 4325} |
| `processes` | {'int': 4325} |
| `pssFallbackProcesses` | {'int': 4325} |
| `pssShmemKb` | {'int': 4325} |
| `shmemKb` | {'int': 4325} |
| `systemdProcesses` | {'int': 4325} |
| `systemdPssKb` | {'int': 4325} |
| `tmpfsDevShmKb` | {'int': 4325} |
| `tmpfsOtherKb` | {'int': 4325} |
| `tmpfsRunKb` | {'int': 4325} |
| `tmpfsRunUserKb` | {'int': 4325} |
| `tmpfsTailnetKb` | {'int': 4325} |
| `tmpfsTotalUsedKb` | {'int': 4325} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4325} |
| `boundedLogPssKb` | {'int': 4325} |
| `boxNodeOtherPssKb` | {'int': 4325} |
| `boxSystemPssKb` | {'int': 4325} |
| `cookiePersistPssKb` | {'int': 4325} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4325} |
| `desktopOtherPssKb` | {'int': 4325} |
| `egressTunnelPssKb` | {'int': 4325} |
| `execDaemonPrimaryPssKb` | {'int': 4325} |
| `execDaemonWindowProcesses` | {'int': 4325} |
| `execDaemonWindowPssKb` | {'int': 4325} |
| `exitWatchPssKb` | {'int': 4325} |
| `kind` | {'str': 4325} |
| `memoryTuning` | {'bool': 4325} |
| `memoryWatchPssKb` | {'int': 4325} |
| `picomPssKb` | {'int': 4325} |
| `playwrightServerPssKb` | {'int': 4325} |
| `playwrightWorkerPssKb` | {'int': 4325} |
| `sandHostPssKb` | {'int': 4325} |
| `sessionSyncPssKb` | {'int': 4325} |
| `storeFusePssKb` | {'int': 4325} |
| `supervisorPssKb` | {'int': 4325} |
| `systemdJournaldPssKb` | {'int': 4325} |
| `systemdOtherPssKb` | {'int': 4325} |
| `trustAnchorsPssKb` | {'int': 4325} |
| `uaGovernorPssKb` | {'int': 4325} |
| `unrecognizedNodeProcesses` | {'int': 4325} |
| `unrecognizedNodePssKb` | {'int': 4325} |
| `unrecognizedOtherPssKb` | {'int': 4325} |
| `webBotAuthPssKb` | {'int': 4325} |
| `websockifyPssKb` | {'int': 4325} |
| `windowRouterPssKb` | {'int': 4325} |
| `x11vncPssKb` | {'int': 4325} |
| `xfcePanelPssKb` | {'int': 4325} |
| `xfwm4PssKb` | {'int': 4325} |
| `xvfbPssKb` | {'int': 4325} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 924} |
| `kind` | {'str': 924} |
| `source` | {'str': 924} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4325 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
