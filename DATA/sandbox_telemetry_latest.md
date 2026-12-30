# sandbox_telemetry_parse — 2026-12-30 22:40:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3763527 lines=5350
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2429 |
| `process_role_sample` | 2429 |
| `store_fuse_start` | 480 |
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
| `chromeBrowserPssKb` | {'int': 2429} |
| `chromeGpuPssKb` | {'int': 2429} |
| `chromeOtherPssKb` | {'int': 2429} |
| `chromeProcesses` | {'int': 2429} |
| `chromeProfiles` | {'int': 2429} |
| `chromeRendererMaxPssKb` | {'int': 2429} |
| `chromeRendererPssKb` | {'int': 2429} |
| `chromeRenderers` | {'int': 2429} |
| `chromeTabs` | {'int': 2429} |
| `chromeTabsProbedProfiles` | {'int': 2429} |
| `chromeUtilityPssKb` | {'int': 2429} |
| `desktopPssKb` | {'int': 2429} |
| `hostPssKb` | {'int': 2429} |
| `initMode` | {'str': 2429} |
| `kind` | {'str': 2429} |
| `memAvailableKb` | {'int': 2429} |
| `memTotalKb` | {'int': 2429} |
| `memoryTuning` | {'bool': 2429} |
| `otherPssKb` | {'int': 2429} |
| `processes` | {'int': 2429} |
| `pssFallbackProcesses` | {'int': 2429} |
| `pssShmemKb` | {'int': 2429} |
| `shmemKb` | {'int': 2429} |
| `systemdProcesses` | {'int': 2429} |
| `systemdPssKb` | {'int': 2429} |
| `tmpfsDevShmKb` | {'int': 2429} |
| `tmpfsOtherKb` | {'int': 2429} |
| `tmpfsRunKb` | {'int': 2429} |
| `tmpfsRunUserKb` | {'int': 2429} |
| `tmpfsTailnetKb` | {'int': 2429} |
| `tmpfsTotalUsedKb` | {'int': 2429} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2429} |
| `boundedLogPssKb` | {'int': 2429} |
| `boxNodeOtherPssKb` | {'int': 2429} |
| `boxSystemPssKb` | {'int': 2429} |
| `cookiePersistPssKb` | {'int': 2429} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2429} |
| `desktopOtherPssKb` | {'int': 2429} |
| `egressTunnelPssKb` | {'int': 2429} |
| `execDaemonPrimaryPssKb` | {'int': 2429} |
| `execDaemonWindowProcesses` | {'int': 2429} |
| `execDaemonWindowPssKb` | {'int': 2429} |
| `exitWatchPssKb` | {'int': 2429} |
| `kind` | {'str': 2429} |
| `memoryTuning` | {'bool': 2429} |
| `memoryWatchPssKb` | {'int': 2429} |
| `picomPssKb` | {'int': 2429} |
| `playwrightServerPssKb` | {'int': 2429} |
| `playwrightWorkerPssKb` | {'int': 2429} |
| `sandHostPssKb` | {'int': 2429} |
| `sessionSyncPssKb` | {'int': 2429} |
| `storeFusePssKb` | {'int': 2429} |
| `supervisorPssKb` | {'int': 2429} |
| `systemdJournaldPssKb` | {'int': 2429} |
| `systemdOtherPssKb` | {'int': 2429} |
| `trustAnchorsPssKb` | {'int': 2429} |
| `uaGovernorPssKb` | {'int': 2429} |
| `unrecognizedNodeProcesses` | {'int': 2429} |
| `unrecognizedNodePssKb` | {'int': 2429} |
| `unrecognizedOtherPssKb` | {'int': 2429} |
| `webBotAuthPssKb` | {'int': 2429} |
| `websockifyPssKb` | {'int': 2429} |
| `windowRouterPssKb` | {'int': 2429} |
| `x11vncPssKb` | {'int': 2429} |
| `xfcePanelPssKb` | {'int': 2429} |
| `xfwm4PssKb` | {'int': 2429} |
| `xvfbPssKb` | {'int': 2429} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 480} |
| `kind` | {'str': 480} |
| `source` | {'str': 480} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2429 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
