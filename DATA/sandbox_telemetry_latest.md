# sandbox_telemetry_parse — 2026-12-30 23:48:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3836403 lines=5454
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2476 |
| `process_role_sample` | 2476 |
| `store_fuse_start` | 490 |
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
| `chromeBrowserPssKb` | {'int': 2476} |
| `chromeGpuPssKb` | {'int': 2476} |
| `chromeOtherPssKb` | {'int': 2476} |
| `chromeProcesses` | {'int': 2476} |
| `chromeProfiles` | {'int': 2476} |
| `chromeRendererMaxPssKb` | {'int': 2476} |
| `chromeRendererPssKb` | {'int': 2476} |
| `chromeRenderers` | {'int': 2476} |
| `chromeTabs` | {'int': 2476} |
| `chromeTabsProbedProfiles` | {'int': 2476} |
| `chromeUtilityPssKb` | {'int': 2476} |
| `desktopPssKb` | {'int': 2476} |
| `hostPssKb` | {'int': 2476} |
| `initMode` | {'str': 2476} |
| `kind` | {'str': 2476} |
| `memAvailableKb` | {'int': 2476} |
| `memTotalKb` | {'int': 2476} |
| `memoryTuning` | {'bool': 2476} |
| `otherPssKb` | {'int': 2476} |
| `processes` | {'int': 2476} |
| `pssFallbackProcesses` | {'int': 2476} |
| `pssShmemKb` | {'int': 2476} |
| `shmemKb` | {'int': 2476} |
| `systemdProcesses` | {'int': 2476} |
| `systemdPssKb` | {'int': 2476} |
| `tmpfsDevShmKb` | {'int': 2476} |
| `tmpfsOtherKb` | {'int': 2476} |
| `tmpfsRunKb` | {'int': 2476} |
| `tmpfsRunUserKb` | {'int': 2476} |
| `tmpfsTailnetKb` | {'int': 2476} |
| `tmpfsTotalUsedKb` | {'int': 2476} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2476} |
| `boundedLogPssKb` | {'int': 2476} |
| `boxNodeOtherPssKb` | {'int': 2476} |
| `boxSystemPssKb` | {'int': 2476} |
| `cookiePersistPssKb` | {'int': 2476} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2476} |
| `desktopOtherPssKb` | {'int': 2476} |
| `egressTunnelPssKb` | {'int': 2476} |
| `execDaemonPrimaryPssKb` | {'int': 2476} |
| `execDaemonWindowProcesses` | {'int': 2476} |
| `execDaemonWindowPssKb` | {'int': 2476} |
| `exitWatchPssKb` | {'int': 2476} |
| `kind` | {'str': 2476} |
| `memoryTuning` | {'bool': 2476} |
| `memoryWatchPssKb` | {'int': 2476} |
| `picomPssKb` | {'int': 2476} |
| `playwrightServerPssKb` | {'int': 2476} |
| `playwrightWorkerPssKb` | {'int': 2476} |
| `sandHostPssKb` | {'int': 2476} |
| `sessionSyncPssKb` | {'int': 2476} |
| `storeFusePssKb` | {'int': 2476} |
| `supervisorPssKb` | {'int': 2476} |
| `systemdJournaldPssKb` | {'int': 2476} |
| `systemdOtherPssKb` | {'int': 2476} |
| `trustAnchorsPssKb` | {'int': 2476} |
| `uaGovernorPssKb` | {'int': 2476} |
| `unrecognizedNodeProcesses` | {'int': 2476} |
| `unrecognizedNodePssKb` | {'int': 2476} |
| `unrecognizedOtherPssKb` | {'int': 2476} |
| `webBotAuthPssKb` | {'int': 2476} |
| `websockifyPssKb` | {'int': 2476} |
| `windowRouterPssKb` | {'int': 2476} |
| `x11vncPssKb` | {'int': 2476} |
| `xfcePanelPssKb` | {'int': 2476} |
| `xfwm4PssKb` | {'int': 2476} |
| `xvfbPssKb` | {'int': 2476} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 490} |
| `kind` | {'str': 490} |
| `source` | {'str': 490} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2476 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
