# sandbox_telemetry_parse — 2026-12-30 22:24:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3747948 lines=5327
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2419 |
| `process_role_sample` | 2419 |
| `store_fuse_start` | 477 |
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
| `chromeBrowserPssKb` | {'int': 2419} |
| `chromeGpuPssKb` | {'int': 2419} |
| `chromeOtherPssKb` | {'int': 2419} |
| `chromeProcesses` | {'int': 2419} |
| `chromeProfiles` | {'int': 2419} |
| `chromeRendererMaxPssKb` | {'int': 2419} |
| `chromeRendererPssKb` | {'int': 2419} |
| `chromeRenderers` | {'int': 2419} |
| `chromeTabs` | {'int': 2419} |
| `chromeTabsProbedProfiles` | {'int': 2419} |
| `chromeUtilityPssKb` | {'int': 2419} |
| `desktopPssKb` | {'int': 2419} |
| `hostPssKb` | {'int': 2419} |
| `initMode` | {'str': 2419} |
| `kind` | {'str': 2419} |
| `memAvailableKb` | {'int': 2419} |
| `memTotalKb` | {'int': 2419} |
| `memoryTuning` | {'bool': 2419} |
| `otherPssKb` | {'int': 2419} |
| `processes` | {'int': 2419} |
| `pssFallbackProcesses` | {'int': 2419} |
| `pssShmemKb` | {'int': 2419} |
| `shmemKb` | {'int': 2419} |
| `systemdProcesses` | {'int': 2419} |
| `systemdPssKb` | {'int': 2419} |
| `tmpfsDevShmKb` | {'int': 2419} |
| `tmpfsOtherKb` | {'int': 2419} |
| `tmpfsRunKb` | {'int': 2419} |
| `tmpfsRunUserKb` | {'int': 2419} |
| `tmpfsTailnetKb` | {'int': 2419} |
| `tmpfsTotalUsedKb` | {'int': 2419} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2419} |
| `boundedLogPssKb` | {'int': 2419} |
| `boxNodeOtherPssKb` | {'int': 2419} |
| `boxSystemPssKb` | {'int': 2419} |
| `cookiePersistPssKb` | {'int': 2419} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2419} |
| `desktopOtherPssKb` | {'int': 2419} |
| `egressTunnelPssKb` | {'int': 2419} |
| `execDaemonPrimaryPssKb` | {'int': 2419} |
| `execDaemonWindowProcesses` | {'int': 2419} |
| `execDaemonWindowPssKb` | {'int': 2419} |
| `exitWatchPssKb` | {'int': 2419} |
| `kind` | {'str': 2419} |
| `memoryTuning` | {'bool': 2419} |
| `memoryWatchPssKb` | {'int': 2419} |
| `picomPssKb` | {'int': 2419} |
| `playwrightServerPssKb` | {'int': 2419} |
| `playwrightWorkerPssKb` | {'int': 2419} |
| `sandHostPssKb` | {'int': 2419} |
| `sessionSyncPssKb` | {'int': 2419} |
| `storeFusePssKb` | {'int': 2419} |
| `supervisorPssKb` | {'int': 2419} |
| `systemdJournaldPssKb` | {'int': 2419} |
| `systemdOtherPssKb` | {'int': 2419} |
| `trustAnchorsPssKb` | {'int': 2419} |
| `uaGovernorPssKb` | {'int': 2419} |
| `unrecognizedNodeProcesses` | {'int': 2419} |
| `unrecognizedNodePssKb` | {'int': 2419} |
| `unrecognizedOtherPssKb` | {'int': 2419} |
| `webBotAuthPssKb` | {'int': 2419} |
| `websockifyPssKb` | {'int': 2419} |
| `windowRouterPssKb` | {'int': 2419} |
| `x11vncPssKb` | {'int': 2419} |
| `xfcePanelPssKb` | {'int': 2419} |
| `xfwm4PssKb` | {'int': 2419} |
| `xvfbPssKb` | {'int': 2419} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 477} |
| `kind` | {'str': 477} |
| `source` | {'str': 477} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2419 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
