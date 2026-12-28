# sandbox_telemetry_parse — 2026-12-29 00:51:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=719654 lines=1030
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 464 |
| `process_role_sample` | 464 |
| `store_fuse_start` | 94 |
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
| `chromeBrowserPssKb` | {'int': 464} |
| `chromeGpuPssKb` | {'int': 464} |
| `chromeOtherPssKb` | {'int': 464} |
| `chromeProcesses` | {'int': 464} |
| `chromeProfiles` | {'int': 464} |
| `chromeRendererMaxPssKb` | {'int': 464} |
| `chromeRendererPssKb` | {'int': 464} |
| `chromeRenderers` | {'int': 464} |
| `chromeTabs` | {'int': 464} |
| `chromeTabsProbedProfiles` | {'int': 464} |
| `chromeUtilityPssKb` | {'int': 464} |
| `desktopPssKb` | {'int': 464} |
| `hostPssKb` | {'int': 464} |
| `initMode` | {'str': 464} |
| `kind` | {'str': 464} |
| `memAvailableKb` | {'int': 464} |
| `memTotalKb` | {'int': 464} |
| `memoryTuning` | {'bool': 464} |
| `otherPssKb` | {'int': 464} |
| `processes` | {'int': 464} |
| `pssFallbackProcesses` | {'int': 464} |
| `pssShmemKb` | {'int': 464} |
| `shmemKb` | {'int': 464} |
| `systemdProcesses` | {'int': 464} |
| `systemdPssKb` | {'int': 464} |
| `tmpfsDevShmKb` | {'int': 464} |
| `tmpfsOtherKb` | {'int': 464} |
| `tmpfsRunKb` | {'int': 464} |
| `tmpfsRunUserKb` | {'int': 464} |
| `tmpfsTailnetKb` | {'int': 464} |
| `tmpfsTotalUsedKb` | {'int': 464} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 464} |
| `boundedLogPssKb` | {'int': 464} |
| `boxNodeOtherPssKb` | {'int': 464} |
| `boxSystemPssKb` | {'int': 464} |
| `cookiePersistPssKb` | {'int': 464} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 464} |
| `desktopOtherPssKb` | {'int': 464} |
| `egressTunnelPssKb` | {'int': 464} |
| `execDaemonPrimaryPssKb` | {'int': 464} |
| `execDaemonWindowProcesses` | {'int': 464} |
| `execDaemonWindowPssKb` | {'int': 464} |
| `exitWatchPssKb` | {'int': 464} |
| `kind` | {'str': 464} |
| `memoryTuning` | {'bool': 464} |
| `memoryWatchPssKb` | {'int': 464} |
| `picomPssKb` | {'int': 464} |
| `playwrightServerPssKb` | {'int': 464} |
| `playwrightWorkerPssKb` | {'int': 464} |
| `sandHostPssKb` | {'int': 464} |
| `sessionSyncPssKb` | {'int': 464} |
| `storeFusePssKb` | {'int': 464} |
| `supervisorPssKb` | {'int': 464} |
| `systemdJournaldPssKb` | {'int': 464} |
| `systemdOtherPssKb` | {'int': 464} |
| `trustAnchorsPssKb` | {'int': 464} |
| `uaGovernorPssKb` | {'int': 464} |
| `unrecognizedNodeProcesses` | {'int': 464} |
| `unrecognizedNodePssKb` | {'int': 464} |
| `unrecognizedOtherPssKb` | {'int': 464} |
| `webBotAuthPssKb` | {'int': 464} |
| `websockifyPssKb` | {'int': 464} |
| `windowRouterPssKb` | {'int': 464} |
| `x11vncPssKb` | {'int': 464} |
| `xfcePanelPssKb` | {'int': 464} |
| `xfwm4PssKb` | {'int': 464} |
| `xvfbPssKb` | {'int': 464} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 94} |
| `kind` | {'str': 94} |
| `source` | {'str': 94} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=464 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
