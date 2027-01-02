# sandbox_telemetry_parse — 2027-01-02 01:15:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6998146 lines=10000
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4514 |
| `process_role_sample` | 4514 |
| `store_fuse_start` | 960 |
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
| `chromeBrowserPssKb` | {'int': 4514} |
| `chromeGpuPssKb` | {'int': 4514} |
| `chromeOtherPssKb` | {'int': 4514} |
| `chromeProcesses` | {'int': 4514} |
| `chromeProfiles` | {'int': 4514} |
| `chromeRendererMaxPssKb` | {'int': 4514} |
| `chromeRendererPssKb` | {'int': 4514} |
| `chromeRenderers` | {'int': 4514} |
| `chromeTabs` | {'int': 4514} |
| `chromeTabsProbedProfiles` | {'int': 4514} |
| `chromeUtilityPssKb` | {'int': 4514} |
| `desktopPssKb` | {'int': 4514} |
| `hostPssKb` | {'int': 4514} |
| `initMode` | {'str': 4514} |
| `kind` | {'str': 4514} |
| `memAvailableKb` | {'int': 4514} |
| `memTotalKb` | {'int': 4514} |
| `memoryTuning` | {'bool': 4514} |
| `otherPssKb` | {'int': 4514} |
| `processes` | {'int': 4514} |
| `pssFallbackProcesses` | {'int': 4514} |
| `pssShmemKb` | {'int': 4514} |
| `shmemKb` | {'int': 4514} |
| `systemdProcesses` | {'int': 4514} |
| `systemdPssKb` | {'int': 4514} |
| `tmpfsDevShmKb` | {'int': 4514} |
| `tmpfsOtherKb` | {'int': 4514} |
| `tmpfsRunKb` | {'int': 4514} |
| `tmpfsRunUserKb` | {'int': 4514} |
| `tmpfsTailnetKb` | {'int': 4514} |
| `tmpfsTotalUsedKb` | {'int': 4514} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4514} |
| `boundedLogPssKb` | {'int': 4514} |
| `boxNodeOtherPssKb` | {'int': 4514} |
| `boxSystemPssKb` | {'int': 4514} |
| `cookiePersistPssKb` | {'int': 4514} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4514} |
| `desktopOtherPssKb` | {'int': 4514} |
| `egressTunnelPssKb` | {'int': 4514} |
| `execDaemonPrimaryPssKb` | {'int': 4514} |
| `execDaemonWindowProcesses` | {'int': 4514} |
| `execDaemonWindowPssKb` | {'int': 4514} |
| `exitWatchPssKb` | {'int': 4514} |
| `kind` | {'str': 4514} |
| `memoryTuning` | {'bool': 4514} |
| `memoryWatchPssKb` | {'int': 4514} |
| `picomPssKb` | {'int': 4514} |
| `playwrightServerPssKb` | {'int': 4514} |
| `playwrightWorkerPssKb` | {'int': 4514} |
| `sandHostPssKb` | {'int': 4514} |
| `sessionSyncPssKb` | {'int': 4514} |
| `storeFusePssKb` | {'int': 4514} |
| `supervisorPssKb` | {'int': 4514} |
| `systemdJournaldPssKb` | {'int': 4514} |
| `systemdOtherPssKb` | {'int': 4514} |
| `trustAnchorsPssKb` | {'int': 4514} |
| `uaGovernorPssKb` | {'int': 4514} |
| `unrecognizedNodeProcesses` | {'int': 4514} |
| `unrecognizedNodePssKb` | {'int': 4514} |
| `unrecognizedOtherPssKb` | {'int': 4514} |
| `webBotAuthPssKb` | {'int': 4514} |
| `websockifyPssKb` | {'int': 4514} |
| `windowRouterPssKb` | {'int': 4514} |
| `x11vncPssKb` | {'int': 4514} |
| `xfcePanelPssKb` | {'int': 4514} |
| `xfwm4PssKb` | {'int': 4514} |
| `xvfbPssKb` | {'int': 4514} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 960} |
| `kind` | {'str': 960} |
| `source` | {'str': 960} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4514 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
