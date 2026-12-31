# sandbox_telemetry_parse — 2026-12-31 02:51:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4022860 lines=5726
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2596 |
| `process_role_sample` | 2596 |
| `store_fuse_start` | 522 |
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
| `chromeBrowserPssKb` | {'int': 2596} |
| `chromeGpuPssKb` | {'int': 2596} |
| `chromeOtherPssKb` | {'int': 2596} |
| `chromeProcesses` | {'int': 2596} |
| `chromeProfiles` | {'int': 2596} |
| `chromeRendererMaxPssKb` | {'int': 2596} |
| `chromeRendererPssKb` | {'int': 2596} |
| `chromeRenderers` | {'int': 2596} |
| `chromeTabs` | {'int': 2596} |
| `chromeTabsProbedProfiles` | {'int': 2596} |
| `chromeUtilityPssKb` | {'int': 2596} |
| `desktopPssKb` | {'int': 2596} |
| `hostPssKb` | {'int': 2596} |
| `initMode` | {'str': 2596} |
| `kind` | {'str': 2596} |
| `memAvailableKb` | {'int': 2596} |
| `memTotalKb` | {'int': 2596} |
| `memoryTuning` | {'bool': 2596} |
| `otherPssKb` | {'int': 2596} |
| `processes` | {'int': 2596} |
| `pssFallbackProcesses` | {'int': 2596} |
| `pssShmemKb` | {'int': 2596} |
| `shmemKb` | {'int': 2596} |
| `systemdProcesses` | {'int': 2596} |
| `systemdPssKb` | {'int': 2596} |
| `tmpfsDevShmKb` | {'int': 2596} |
| `tmpfsOtherKb` | {'int': 2596} |
| `tmpfsRunKb` | {'int': 2596} |
| `tmpfsRunUserKb` | {'int': 2596} |
| `tmpfsTailnetKb` | {'int': 2596} |
| `tmpfsTotalUsedKb` | {'int': 2596} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2596} |
| `boundedLogPssKb` | {'int': 2596} |
| `boxNodeOtherPssKb` | {'int': 2596} |
| `boxSystemPssKb` | {'int': 2596} |
| `cookiePersistPssKb` | {'int': 2596} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2596} |
| `desktopOtherPssKb` | {'int': 2596} |
| `egressTunnelPssKb` | {'int': 2596} |
| `execDaemonPrimaryPssKb` | {'int': 2596} |
| `execDaemonWindowProcesses` | {'int': 2596} |
| `execDaemonWindowPssKb` | {'int': 2596} |
| `exitWatchPssKb` | {'int': 2596} |
| `kind` | {'str': 2596} |
| `memoryTuning` | {'bool': 2596} |
| `memoryWatchPssKb` | {'int': 2596} |
| `picomPssKb` | {'int': 2596} |
| `playwrightServerPssKb` | {'int': 2596} |
| `playwrightWorkerPssKb` | {'int': 2596} |
| `sandHostPssKb` | {'int': 2596} |
| `sessionSyncPssKb` | {'int': 2596} |
| `storeFusePssKb` | {'int': 2596} |
| `supervisorPssKb` | {'int': 2596} |
| `systemdJournaldPssKb` | {'int': 2596} |
| `systemdOtherPssKb` | {'int': 2596} |
| `trustAnchorsPssKb` | {'int': 2596} |
| `uaGovernorPssKb` | {'int': 2596} |
| `unrecognizedNodeProcesses` | {'int': 2596} |
| `unrecognizedNodePssKb` | {'int': 2596} |
| `unrecognizedOtherPssKb` | {'int': 2596} |
| `webBotAuthPssKb` | {'int': 2596} |
| `websockifyPssKb` | {'int': 2596} |
| `windowRouterPssKb` | {'int': 2596} |
| `x11vncPssKb` | {'int': 2596} |
| `xfcePanelPssKb` | {'int': 2596} |
| `xfwm4PssKb` | {'int': 2596} |
| `xvfbPssKb` | {'int': 2596} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 522} |
| `kind` | {'str': 522} |
| `source` | {'str': 522} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2596 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
