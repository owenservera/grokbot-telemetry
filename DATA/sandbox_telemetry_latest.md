# sandbox_telemetry_parse — 2027-01-01 04:32:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5670323 lines=8093
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3658 |
| `process_role_sample` | 3658 |
| `store_fuse_start` | 765 |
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
| `chromeBrowserPssKb` | {'int': 3658} |
| `chromeGpuPssKb` | {'int': 3658} |
| `chromeOtherPssKb` | {'int': 3658} |
| `chromeProcesses` | {'int': 3658} |
| `chromeProfiles` | {'int': 3658} |
| `chromeRendererMaxPssKb` | {'int': 3658} |
| `chromeRendererPssKb` | {'int': 3658} |
| `chromeRenderers` | {'int': 3658} |
| `chromeTabs` | {'int': 3658} |
| `chromeTabsProbedProfiles` | {'int': 3658} |
| `chromeUtilityPssKb` | {'int': 3658} |
| `desktopPssKb` | {'int': 3658} |
| `hostPssKb` | {'int': 3658} |
| `initMode` | {'str': 3658} |
| `kind` | {'str': 3658} |
| `memAvailableKb` | {'int': 3658} |
| `memTotalKb` | {'int': 3658} |
| `memoryTuning` | {'bool': 3658} |
| `otherPssKb` | {'int': 3658} |
| `processes` | {'int': 3658} |
| `pssFallbackProcesses` | {'int': 3658} |
| `pssShmemKb` | {'int': 3658} |
| `shmemKb` | {'int': 3658} |
| `systemdProcesses` | {'int': 3658} |
| `systemdPssKb` | {'int': 3658} |
| `tmpfsDevShmKb` | {'int': 3658} |
| `tmpfsOtherKb` | {'int': 3658} |
| `tmpfsRunKb` | {'int': 3658} |
| `tmpfsRunUserKb` | {'int': 3658} |
| `tmpfsTailnetKb` | {'int': 3658} |
| `tmpfsTotalUsedKb` | {'int': 3658} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3658} |
| `boundedLogPssKb` | {'int': 3658} |
| `boxNodeOtherPssKb` | {'int': 3658} |
| `boxSystemPssKb` | {'int': 3658} |
| `cookiePersistPssKb` | {'int': 3658} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3658} |
| `desktopOtherPssKb` | {'int': 3658} |
| `egressTunnelPssKb` | {'int': 3658} |
| `execDaemonPrimaryPssKb` | {'int': 3658} |
| `execDaemonWindowProcesses` | {'int': 3658} |
| `execDaemonWindowPssKb` | {'int': 3658} |
| `exitWatchPssKb` | {'int': 3658} |
| `kind` | {'str': 3658} |
| `memoryTuning` | {'bool': 3658} |
| `memoryWatchPssKb` | {'int': 3658} |
| `picomPssKb` | {'int': 3658} |
| `playwrightServerPssKb` | {'int': 3658} |
| `playwrightWorkerPssKb` | {'int': 3658} |
| `sandHostPssKb` | {'int': 3658} |
| `sessionSyncPssKb` | {'int': 3658} |
| `storeFusePssKb` | {'int': 3658} |
| `supervisorPssKb` | {'int': 3658} |
| `systemdJournaldPssKb` | {'int': 3658} |
| `systemdOtherPssKb` | {'int': 3658} |
| `trustAnchorsPssKb` | {'int': 3658} |
| `uaGovernorPssKb` | {'int': 3658} |
| `unrecognizedNodeProcesses` | {'int': 3658} |
| `unrecognizedNodePssKb` | {'int': 3658} |
| `unrecognizedOtherPssKb` | {'int': 3658} |
| `webBotAuthPssKb` | {'int': 3658} |
| `websockifyPssKb` | {'int': 3658} |
| `windowRouterPssKb` | {'int': 3658} |
| `x11vncPssKb` | {'int': 3658} |
| `xfcePanelPssKb` | {'int': 3658} |
| `xfwm4PssKb` | {'int': 3658} |
| `xvfbPssKb` | {'int': 3658} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 765} |
| `kind` | {'str': 765} |
| `source` | {'str': 765} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3658 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
