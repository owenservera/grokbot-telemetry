# sandbox_telemetry_parse — 2026-12-31 10:13:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4492465 lines=6395
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2899 |
| `process_role_sample` | 2899 |
| `store_fuse_start` | 585 |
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
| `chromeBrowserPssKb` | {'int': 2899} |
| `chromeGpuPssKb` | {'int': 2899} |
| `chromeOtherPssKb` | {'int': 2899} |
| `chromeProcesses` | {'int': 2899} |
| `chromeProfiles` | {'int': 2899} |
| `chromeRendererMaxPssKb` | {'int': 2899} |
| `chromeRendererPssKb` | {'int': 2899} |
| `chromeRenderers` | {'int': 2899} |
| `chromeTabs` | {'int': 2899} |
| `chromeTabsProbedProfiles` | {'int': 2899} |
| `chromeUtilityPssKb` | {'int': 2899} |
| `desktopPssKb` | {'int': 2899} |
| `hostPssKb` | {'int': 2899} |
| `initMode` | {'str': 2899} |
| `kind` | {'str': 2899} |
| `memAvailableKb` | {'int': 2899} |
| `memTotalKb` | {'int': 2899} |
| `memoryTuning` | {'bool': 2899} |
| `otherPssKb` | {'int': 2899} |
| `processes` | {'int': 2899} |
| `pssFallbackProcesses` | {'int': 2899} |
| `pssShmemKb` | {'int': 2899} |
| `shmemKb` | {'int': 2899} |
| `systemdProcesses` | {'int': 2899} |
| `systemdPssKb` | {'int': 2899} |
| `tmpfsDevShmKb` | {'int': 2899} |
| `tmpfsOtherKb` | {'int': 2899} |
| `tmpfsRunKb` | {'int': 2899} |
| `tmpfsRunUserKb` | {'int': 2899} |
| `tmpfsTailnetKb` | {'int': 2899} |
| `tmpfsTotalUsedKb` | {'int': 2899} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2899} |
| `boundedLogPssKb` | {'int': 2899} |
| `boxNodeOtherPssKb` | {'int': 2899} |
| `boxSystemPssKb` | {'int': 2899} |
| `cookiePersistPssKb` | {'int': 2899} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2899} |
| `desktopOtherPssKb` | {'int': 2899} |
| `egressTunnelPssKb` | {'int': 2899} |
| `execDaemonPrimaryPssKb` | {'int': 2899} |
| `execDaemonWindowProcesses` | {'int': 2899} |
| `execDaemonWindowPssKb` | {'int': 2899} |
| `exitWatchPssKb` | {'int': 2899} |
| `kind` | {'str': 2899} |
| `memoryTuning` | {'bool': 2899} |
| `memoryWatchPssKb` | {'int': 2899} |
| `picomPssKb` | {'int': 2899} |
| `playwrightServerPssKb` | {'int': 2899} |
| `playwrightWorkerPssKb` | {'int': 2899} |
| `sandHostPssKb` | {'int': 2899} |
| `sessionSyncPssKb` | {'int': 2899} |
| `storeFusePssKb` | {'int': 2899} |
| `supervisorPssKb` | {'int': 2899} |
| `systemdJournaldPssKb` | {'int': 2899} |
| `systemdOtherPssKb` | {'int': 2899} |
| `trustAnchorsPssKb` | {'int': 2899} |
| `uaGovernorPssKb` | {'int': 2899} |
| `unrecognizedNodeProcesses` | {'int': 2899} |
| `unrecognizedNodePssKb` | {'int': 2899} |
| `unrecognizedOtherPssKb` | {'int': 2899} |
| `webBotAuthPssKb` | {'int': 2899} |
| `websockifyPssKb` | {'int': 2899} |
| `windowRouterPssKb` | {'int': 2899} |
| `x11vncPssKb` | {'int': 2899} |
| `xfcePanelPssKb` | {'int': 2899} |
| `xfwm4PssKb` | {'int': 2899} |
| `xvfbPssKb` | {'int': 2899} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 585} |
| `kind` | {'str': 585} |
| `source` | {'str': 585} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2899 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
