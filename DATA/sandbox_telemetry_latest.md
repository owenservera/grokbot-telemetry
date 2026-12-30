# sandbox_telemetry_parse — 2026-12-30 22:51:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3774418 lines=5366
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2436 |
| `process_role_sample` | 2436 |
| `store_fuse_start` | 482 |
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
| `chromeBrowserPssKb` | {'int': 2436} |
| `chromeGpuPssKb` | {'int': 2436} |
| `chromeOtherPssKb` | {'int': 2436} |
| `chromeProcesses` | {'int': 2436} |
| `chromeProfiles` | {'int': 2436} |
| `chromeRendererMaxPssKb` | {'int': 2436} |
| `chromeRendererPssKb` | {'int': 2436} |
| `chromeRenderers` | {'int': 2436} |
| `chromeTabs` | {'int': 2436} |
| `chromeTabsProbedProfiles` | {'int': 2436} |
| `chromeUtilityPssKb` | {'int': 2436} |
| `desktopPssKb` | {'int': 2436} |
| `hostPssKb` | {'int': 2436} |
| `initMode` | {'str': 2436} |
| `kind` | {'str': 2436} |
| `memAvailableKb` | {'int': 2436} |
| `memTotalKb` | {'int': 2436} |
| `memoryTuning` | {'bool': 2436} |
| `otherPssKb` | {'int': 2436} |
| `processes` | {'int': 2436} |
| `pssFallbackProcesses` | {'int': 2436} |
| `pssShmemKb` | {'int': 2436} |
| `shmemKb` | {'int': 2436} |
| `systemdProcesses` | {'int': 2436} |
| `systemdPssKb` | {'int': 2436} |
| `tmpfsDevShmKb` | {'int': 2436} |
| `tmpfsOtherKb` | {'int': 2436} |
| `tmpfsRunKb` | {'int': 2436} |
| `tmpfsRunUserKb` | {'int': 2436} |
| `tmpfsTailnetKb` | {'int': 2436} |
| `tmpfsTotalUsedKb` | {'int': 2436} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2436} |
| `boundedLogPssKb` | {'int': 2436} |
| `boxNodeOtherPssKb` | {'int': 2436} |
| `boxSystemPssKb` | {'int': 2436} |
| `cookiePersistPssKb` | {'int': 2436} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2436} |
| `desktopOtherPssKb` | {'int': 2436} |
| `egressTunnelPssKb` | {'int': 2436} |
| `execDaemonPrimaryPssKb` | {'int': 2436} |
| `execDaemonWindowProcesses` | {'int': 2436} |
| `execDaemonWindowPssKb` | {'int': 2436} |
| `exitWatchPssKb` | {'int': 2436} |
| `kind` | {'str': 2436} |
| `memoryTuning` | {'bool': 2436} |
| `memoryWatchPssKb` | {'int': 2436} |
| `picomPssKb` | {'int': 2436} |
| `playwrightServerPssKb` | {'int': 2436} |
| `playwrightWorkerPssKb` | {'int': 2436} |
| `sandHostPssKb` | {'int': 2436} |
| `sessionSyncPssKb` | {'int': 2436} |
| `storeFusePssKb` | {'int': 2436} |
| `supervisorPssKb` | {'int': 2436} |
| `systemdJournaldPssKb` | {'int': 2436} |
| `systemdOtherPssKb` | {'int': 2436} |
| `trustAnchorsPssKb` | {'int': 2436} |
| `uaGovernorPssKb` | {'int': 2436} |
| `unrecognizedNodeProcesses` | {'int': 2436} |
| `unrecognizedNodePssKb` | {'int': 2436} |
| `unrecognizedOtherPssKb` | {'int': 2436} |
| `webBotAuthPssKb` | {'int': 2436} |
| `websockifyPssKb` | {'int': 2436} |
| `windowRouterPssKb` | {'int': 2436} |
| `x11vncPssKb` | {'int': 2436} |
| `xfcePanelPssKb` | {'int': 2436} |
| `xfwm4PssKb` | {'int': 2436} |
| `xvfbPssKb` | {'int': 2436} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 482} |
| `kind` | {'str': 482} |
| `source` | {'str': 482} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2436 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
