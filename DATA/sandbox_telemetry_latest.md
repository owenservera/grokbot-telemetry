# sandbox_telemetry_parse — 2027-01-01 01:29:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5477672 lines=7813
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3534 |
| `process_role_sample` | 3534 |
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
| `chromeBrowserPssKb` | {'int': 3534} |
| `chromeGpuPssKb` | {'int': 3534} |
| `chromeOtherPssKb` | {'int': 3534} |
| `chromeProcesses` | {'int': 3534} |
| `chromeProfiles` | {'int': 3534} |
| `chromeRendererMaxPssKb` | {'int': 3534} |
| `chromeRendererPssKb` | {'int': 3534} |
| `chromeRenderers` | {'int': 3534} |
| `chromeTabs` | {'int': 3534} |
| `chromeTabsProbedProfiles` | {'int': 3534} |
| `chromeUtilityPssKb` | {'int': 3534} |
| `desktopPssKb` | {'int': 3534} |
| `hostPssKb` | {'int': 3534} |
| `initMode` | {'str': 3534} |
| `kind` | {'str': 3534} |
| `memAvailableKb` | {'int': 3534} |
| `memTotalKb` | {'int': 3534} |
| `memoryTuning` | {'bool': 3534} |
| `otherPssKb` | {'int': 3534} |
| `processes` | {'int': 3534} |
| `pssFallbackProcesses` | {'int': 3534} |
| `pssShmemKb` | {'int': 3534} |
| `shmemKb` | {'int': 3534} |
| `systemdProcesses` | {'int': 3534} |
| `systemdPssKb` | {'int': 3534} |
| `tmpfsDevShmKb` | {'int': 3534} |
| `tmpfsOtherKb` | {'int': 3534} |
| `tmpfsRunKb` | {'int': 3534} |
| `tmpfsRunUserKb` | {'int': 3534} |
| `tmpfsTailnetKb` | {'int': 3534} |
| `tmpfsTotalUsedKb` | {'int': 3534} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3534} |
| `boundedLogPssKb` | {'int': 3534} |
| `boxNodeOtherPssKb` | {'int': 3534} |
| `boxSystemPssKb` | {'int': 3534} |
| `cookiePersistPssKb` | {'int': 3534} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3534} |
| `desktopOtherPssKb` | {'int': 3534} |
| `egressTunnelPssKb` | {'int': 3534} |
| `execDaemonPrimaryPssKb` | {'int': 3534} |
| `execDaemonWindowProcesses` | {'int': 3534} |
| `execDaemonWindowPssKb` | {'int': 3534} |
| `exitWatchPssKb` | {'int': 3534} |
| `kind` | {'str': 3534} |
| `memoryTuning` | {'bool': 3534} |
| `memoryWatchPssKb` | {'int': 3534} |
| `picomPssKb` | {'int': 3534} |
| `playwrightServerPssKb` | {'int': 3534} |
| `playwrightWorkerPssKb` | {'int': 3534} |
| `sandHostPssKb` | {'int': 3534} |
| `sessionSyncPssKb` | {'int': 3534} |
| `storeFusePssKb` | {'int': 3534} |
| `supervisorPssKb` | {'int': 3534} |
| `systemdJournaldPssKb` | {'int': 3534} |
| `systemdOtherPssKb` | {'int': 3534} |
| `trustAnchorsPssKb` | {'int': 3534} |
| `uaGovernorPssKb` | {'int': 3534} |
| `unrecognizedNodeProcesses` | {'int': 3534} |
| `unrecognizedNodePssKb` | {'int': 3534} |
| `unrecognizedOtherPssKb` | {'int': 3534} |
| `webBotAuthPssKb` | {'int': 3534} |
| `websockifyPssKb` | {'int': 3534} |
| `windowRouterPssKb` | {'int': 3534} |
| `x11vncPssKb` | {'int': 3534} |
| `xfcePanelPssKb` | {'int': 3534} |
| `xfwm4PssKb` | {'int': 3534} |
| `xvfbPssKb` | {'int': 3534} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 733} |
| `kind` | {'str': 733} |
| `source` | {'str': 733} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3534 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
