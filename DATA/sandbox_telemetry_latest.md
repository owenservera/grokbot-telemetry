# sandbox_telemetry_parse — 2026-12-31 09:32:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4450606 lines=6335
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2872 |
| `process_role_sample` | 2872 |
| `store_fuse_start` | 579 |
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
| `chromeBrowserPssKb` | {'int': 2872} |
| `chromeGpuPssKb` | {'int': 2872} |
| `chromeOtherPssKb` | {'int': 2872} |
| `chromeProcesses` | {'int': 2872} |
| `chromeProfiles` | {'int': 2872} |
| `chromeRendererMaxPssKb` | {'int': 2872} |
| `chromeRendererPssKb` | {'int': 2872} |
| `chromeRenderers` | {'int': 2872} |
| `chromeTabs` | {'int': 2872} |
| `chromeTabsProbedProfiles` | {'int': 2872} |
| `chromeUtilityPssKb` | {'int': 2872} |
| `desktopPssKb` | {'int': 2872} |
| `hostPssKb` | {'int': 2872} |
| `initMode` | {'str': 2872} |
| `kind` | {'str': 2872} |
| `memAvailableKb` | {'int': 2872} |
| `memTotalKb` | {'int': 2872} |
| `memoryTuning` | {'bool': 2872} |
| `otherPssKb` | {'int': 2872} |
| `processes` | {'int': 2872} |
| `pssFallbackProcesses` | {'int': 2872} |
| `pssShmemKb` | {'int': 2872} |
| `shmemKb` | {'int': 2872} |
| `systemdProcesses` | {'int': 2872} |
| `systemdPssKb` | {'int': 2872} |
| `tmpfsDevShmKb` | {'int': 2872} |
| `tmpfsOtherKb` | {'int': 2872} |
| `tmpfsRunKb` | {'int': 2872} |
| `tmpfsRunUserKb` | {'int': 2872} |
| `tmpfsTailnetKb` | {'int': 2872} |
| `tmpfsTotalUsedKb` | {'int': 2872} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2872} |
| `boundedLogPssKb` | {'int': 2872} |
| `boxNodeOtherPssKb` | {'int': 2872} |
| `boxSystemPssKb` | {'int': 2872} |
| `cookiePersistPssKb` | {'int': 2872} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2872} |
| `desktopOtherPssKb` | {'int': 2872} |
| `egressTunnelPssKb` | {'int': 2872} |
| `execDaemonPrimaryPssKb` | {'int': 2872} |
| `execDaemonWindowProcesses` | {'int': 2872} |
| `execDaemonWindowPssKb` | {'int': 2872} |
| `exitWatchPssKb` | {'int': 2872} |
| `kind` | {'str': 2872} |
| `memoryTuning` | {'bool': 2872} |
| `memoryWatchPssKb` | {'int': 2872} |
| `picomPssKb` | {'int': 2872} |
| `playwrightServerPssKb` | {'int': 2872} |
| `playwrightWorkerPssKb` | {'int': 2872} |
| `sandHostPssKb` | {'int': 2872} |
| `sessionSyncPssKb` | {'int': 2872} |
| `storeFusePssKb` | {'int': 2872} |
| `supervisorPssKb` | {'int': 2872} |
| `systemdJournaldPssKb` | {'int': 2872} |
| `systemdOtherPssKb` | {'int': 2872} |
| `trustAnchorsPssKb` | {'int': 2872} |
| `uaGovernorPssKb` | {'int': 2872} |
| `unrecognizedNodeProcesses` | {'int': 2872} |
| `unrecognizedNodePssKb` | {'int': 2872} |
| `unrecognizedOtherPssKb` | {'int': 2872} |
| `webBotAuthPssKb` | {'int': 2872} |
| `websockifyPssKb` | {'int': 2872} |
| `windowRouterPssKb` | {'int': 2872} |
| `x11vncPssKb` | {'int': 2872} |
| `xfcePanelPssKb` | {'int': 2872} |
| `xfwm4PssKb` | {'int': 2872} |
| `xvfbPssKb` | {'int': 2872} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 579} |
| `kind` | {'str': 579} |
| `source` | {'str': 579} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2872 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
