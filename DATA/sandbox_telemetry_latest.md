# sandbox_telemetry_parse — 2027-01-01 22:54:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6846441 lines=9786
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4416 |
| `process_role_sample` | 4416 |
| `store_fuse_start` | 942 |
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
| `chromeBrowserPssKb` | {'int': 4416} |
| `chromeGpuPssKb` | {'int': 4416} |
| `chromeOtherPssKb` | {'int': 4416} |
| `chromeProcesses` | {'int': 4416} |
| `chromeProfiles` | {'int': 4416} |
| `chromeRendererMaxPssKb` | {'int': 4416} |
| `chromeRendererPssKb` | {'int': 4416} |
| `chromeRenderers` | {'int': 4416} |
| `chromeTabs` | {'int': 4416} |
| `chromeTabsProbedProfiles` | {'int': 4416} |
| `chromeUtilityPssKb` | {'int': 4416} |
| `desktopPssKb` | {'int': 4416} |
| `hostPssKb` | {'int': 4416} |
| `initMode` | {'str': 4416} |
| `kind` | {'str': 4416} |
| `memAvailableKb` | {'int': 4416} |
| `memTotalKb` | {'int': 4416} |
| `memoryTuning` | {'bool': 4416} |
| `otherPssKb` | {'int': 4416} |
| `processes` | {'int': 4416} |
| `pssFallbackProcesses` | {'int': 4416} |
| `pssShmemKb` | {'int': 4416} |
| `shmemKb` | {'int': 4416} |
| `systemdProcesses` | {'int': 4416} |
| `systemdPssKb` | {'int': 4416} |
| `tmpfsDevShmKb` | {'int': 4416} |
| `tmpfsOtherKb` | {'int': 4416} |
| `tmpfsRunKb` | {'int': 4416} |
| `tmpfsRunUserKb` | {'int': 4416} |
| `tmpfsTailnetKb` | {'int': 4416} |
| `tmpfsTotalUsedKb` | {'int': 4416} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4416} |
| `boundedLogPssKb` | {'int': 4416} |
| `boxNodeOtherPssKb` | {'int': 4416} |
| `boxSystemPssKb` | {'int': 4416} |
| `cookiePersistPssKb` | {'int': 4416} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4416} |
| `desktopOtherPssKb` | {'int': 4416} |
| `egressTunnelPssKb` | {'int': 4416} |
| `execDaemonPrimaryPssKb` | {'int': 4416} |
| `execDaemonWindowProcesses` | {'int': 4416} |
| `execDaemonWindowPssKb` | {'int': 4416} |
| `exitWatchPssKb` | {'int': 4416} |
| `kind` | {'str': 4416} |
| `memoryTuning` | {'bool': 4416} |
| `memoryWatchPssKb` | {'int': 4416} |
| `picomPssKb` | {'int': 4416} |
| `playwrightServerPssKb` | {'int': 4416} |
| `playwrightWorkerPssKb` | {'int': 4416} |
| `sandHostPssKb` | {'int': 4416} |
| `sessionSyncPssKb` | {'int': 4416} |
| `storeFusePssKb` | {'int': 4416} |
| `supervisorPssKb` | {'int': 4416} |
| `systemdJournaldPssKb` | {'int': 4416} |
| `systemdOtherPssKb` | {'int': 4416} |
| `trustAnchorsPssKb` | {'int': 4416} |
| `uaGovernorPssKb` | {'int': 4416} |
| `unrecognizedNodeProcesses` | {'int': 4416} |
| `unrecognizedNodePssKb` | {'int': 4416} |
| `unrecognizedOtherPssKb` | {'int': 4416} |
| `webBotAuthPssKb` | {'int': 4416} |
| `websockifyPssKb` | {'int': 4416} |
| `windowRouterPssKb` | {'int': 4416} |
| `x11vncPssKb` | {'int': 4416} |
| `xfcePanelPssKb` | {'int': 4416} |
| `xfwm4PssKb` | {'int': 4416} |
| `xvfbPssKb` | {'int': 4416} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 942} |
| `kind` | {'str': 942} |
| `source` | {'str': 942} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4416 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
