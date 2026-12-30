# sandbox_telemetry_parse — 2026-12-30 20:14:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3595861 lines=5109
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2321 |
| `process_role_sample` | 2321 |
| `store_fuse_start` | 457 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2321} |
| `chromeGpuPssKb` | {'int': 2321} |
| `chromeOtherPssKb` | {'int': 2321} |
| `chromeProcesses` | {'int': 2321} |
| `chromeProfiles` | {'int': 2321} |
| `chromeRendererMaxPssKb` | {'int': 2321} |
| `chromeRendererPssKb` | {'int': 2321} |
| `chromeRenderers` | {'int': 2321} |
| `chromeTabs` | {'int': 2321} |
| `chromeTabsProbedProfiles` | {'int': 2321} |
| `chromeUtilityPssKb` | {'int': 2321} |
| `desktopPssKb` | {'int': 2321} |
| `hostPssKb` | {'int': 2321} |
| `initMode` | {'str': 2321} |
| `kind` | {'str': 2321} |
| `memAvailableKb` | {'int': 2321} |
| `memTotalKb` | {'int': 2321} |
| `memoryTuning` | {'bool': 2321} |
| `otherPssKb` | {'int': 2321} |
| `processes` | {'int': 2321} |
| `pssFallbackProcesses` | {'int': 2321} |
| `pssShmemKb` | {'int': 2321} |
| `shmemKb` | {'int': 2321} |
| `systemdProcesses` | {'int': 2321} |
| `systemdPssKb` | {'int': 2321} |
| `tmpfsDevShmKb` | {'int': 2321} |
| `tmpfsOtherKb` | {'int': 2321} |
| `tmpfsRunKb` | {'int': 2321} |
| `tmpfsRunUserKb` | {'int': 2321} |
| `tmpfsTailnetKb` | {'int': 2321} |
| `tmpfsTotalUsedKb` | {'int': 2321} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2321} |
| `boundedLogPssKb` | {'int': 2321} |
| `boxNodeOtherPssKb` | {'int': 2321} |
| `boxSystemPssKb` | {'int': 2321} |
| `cookiePersistPssKb` | {'int': 2321} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2321} |
| `desktopOtherPssKb` | {'int': 2321} |
| `egressTunnelPssKb` | {'int': 2321} |
| `execDaemonPrimaryPssKb` | {'int': 2321} |
| `execDaemonWindowProcesses` | {'int': 2321} |
| `execDaemonWindowPssKb` | {'int': 2321} |
| `exitWatchPssKb` | {'int': 2321} |
| `kind` | {'str': 2321} |
| `memoryTuning` | {'bool': 2321} |
| `memoryWatchPssKb` | {'int': 2321} |
| `picomPssKb` | {'int': 2321} |
| `playwrightServerPssKb` | {'int': 2321} |
| `playwrightWorkerPssKb` | {'int': 2321} |
| `sandHostPssKb` | {'int': 2321} |
| `sessionSyncPssKb` | {'int': 2321} |
| `storeFusePssKb` | {'int': 2321} |
| `supervisorPssKb` | {'int': 2321} |
| `systemdJournaldPssKb` | {'int': 2321} |
| `systemdOtherPssKb` | {'int': 2321} |
| `trustAnchorsPssKb` | {'int': 2321} |
| `uaGovernorPssKb` | {'int': 2321} |
| `unrecognizedNodeProcesses` | {'int': 2321} |
| `unrecognizedNodePssKb` | {'int': 2321} |
| `unrecognizedOtherPssKb` | {'int': 2321} |
| `webBotAuthPssKb` | {'int': 2321} |
| `websockifyPssKb` | {'int': 2321} |
| `windowRouterPssKb` | {'int': 2321} |
| `x11vncPssKb` | {'int': 2321} |
| `xfcePanelPssKb` | {'int': 2321} |
| `xfwm4PssKb` | {'int': 2321} |
| `xvfbPssKb` | {'int': 2321} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 457} |
| `kind` | {'str': 457} |
| `source` | {'str': 457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2321 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
