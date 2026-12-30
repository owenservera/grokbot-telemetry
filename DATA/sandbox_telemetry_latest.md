# sandbox_telemetry_parse — 2026-12-30 15:47:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3310503 lines=4699
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2137 |
| `process_role_sample` | 2137 |
| `store_fuse_start` | 417 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2137} |
| `chromeGpuPssKb` | {'int': 2137} |
| `chromeOtherPssKb` | {'int': 2137} |
| `chromeProcesses` | {'int': 2137} |
| `chromeProfiles` | {'int': 2137} |
| `chromeRendererMaxPssKb` | {'int': 2137} |
| `chromeRendererPssKb` | {'int': 2137} |
| `chromeRenderers` | {'int': 2137} |
| `chromeTabs` | {'int': 2137} |
| `chromeTabsProbedProfiles` | {'int': 2137} |
| `chromeUtilityPssKb` | {'int': 2137} |
| `desktopPssKb` | {'int': 2137} |
| `hostPssKb` | {'int': 2137} |
| `initMode` | {'str': 2137} |
| `kind` | {'str': 2137} |
| `memAvailableKb` | {'int': 2137} |
| `memTotalKb` | {'int': 2137} |
| `memoryTuning` | {'bool': 2137} |
| `otherPssKb` | {'int': 2137} |
| `processes` | {'int': 2137} |
| `pssFallbackProcesses` | {'int': 2137} |
| `pssShmemKb` | {'int': 2137} |
| `shmemKb` | {'int': 2137} |
| `systemdProcesses` | {'int': 2137} |
| `systemdPssKb` | {'int': 2137} |
| `tmpfsDevShmKb` | {'int': 2137} |
| `tmpfsOtherKb` | {'int': 2137} |
| `tmpfsRunKb` | {'int': 2137} |
| `tmpfsRunUserKb` | {'int': 2137} |
| `tmpfsTailnetKb` | {'int': 2137} |
| `tmpfsTotalUsedKb` | {'int': 2137} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2137} |
| `boundedLogPssKb` | {'int': 2137} |
| `boxNodeOtherPssKb` | {'int': 2137} |
| `boxSystemPssKb` | {'int': 2137} |
| `cookiePersistPssKb` | {'int': 2137} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2137} |
| `desktopOtherPssKb` | {'int': 2137} |
| `egressTunnelPssKb` | {'int': 2137} |
| `execDaemonPrimaryPssKb` | {'int': 2137} |
| `execDaemonWindowProcesses` | {'int': 2137} |
| `execDaemonWindowPssKb` | {'int': 2137} |
| `exitWatchPssKb` | {'int': 2137} |
| `kind` | {'str': 2137} |
| `memoryTuning` | {'bool': 2137} |
| `memoryWatchPssKb` | {'int': 2137} |
| `picomPssKb` | {'int': 2137} |
| `playwrightServerPssKb` | {'int': 2137} |
| `playwrightWorkerPssKb` | {'int': 2137} |
| `sandHostPssKb` | {'int': 2137} |
| `sessionSyncPssKb` | {'int': 2137} |
| `storeFusePssKb` | {'int': 2137} |
| `supervisorPssKb` | {'int': 2137} |
| `systemdJournaldPssKb` | {'int': 2137} |
| `systemdOtherPssKb` | {'int': 2137} |
| `trustAnchorsPssKb` | {'int': 2137} |
| `uaGovernorPssKb` | {'int': 2137} |
| `unrecognizedNodeProcesses` | {'int': 2137} |
| `unrecognizedNodePssKb` | {'int': 2137} |
| `unrecognizedOtherPssKb` | {'int': 2137} |
| `webBotAuthPssKb` | {'int': 2137} |
| `websockifyPssKb` | {'int': 2137} |
| `windowRouterPssKb` | {'int': 2137} |
| `x11vncPssKb` | {'int': 2137} |
| `xfcePanelPssKb` | {'int': 2137} |
| `xfwm4PssKb` | {'int': 2137} |
| `xvfbPssKb` | {'int': 2137} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 417} |
| `kind` | {'str': 417} |
| `source` | {'str': 417} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2137 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
