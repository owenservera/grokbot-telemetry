# sandbox_telemetry_parse — 2026-12-30 20:22:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3602083 lines=5118
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2325 |
| `process_role_sample` | 2325 |
| `store_fuse_start` | 458 |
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
| `chromeBrowserPssKb` | {'int': 2325} |
| `chromeGpuPssKb` | {'int': 2325} |
| `chromeOtherPssKb` | {'int': 2325} |
| `chromeProcesses` | {'int': 2325} |
| `chromeProfiles` | {'int': 2325} |
| `chromeRendererMaxPssKb` | {'int': 2325} |
| `chromeRendererPssKb` | {'int': 2325} |
| `chromeRenderers` | {'int': 2325} |
| `chromeTabs` | {'int': 2325} |
| `chromeTabsProbedProfiles` | {'int': 2325} |
| `chromeUtilityPssKb` | {'int': 2325} |
| `desktopPssKb` | {'int': 2325} |
| `hostPssKb` | {'int': 2325} |
| `initMode` | {'str': 2325} |
| `kind` | {'str': 2325} |
| `memAvailableKb` | {'int': 2325} |
| `memTotalKb` | {'int': 2325} |
| `memoryTuning` | {'bool': 2325} |
| `otherPssKb` | {'int': 2325} |
| `processes` | {'int': 2325} |
| `pssFallbackProcesses` | {'int': 2325} |
| `pssShmemKb` | {'int': 2325} |
| `shmemKb` | {'int': 2325} |
| `systemdProcesses` | {'int': 2325} |
| `systemdPssKb` | {'int': 2325} |
| `tmpfsDevShmKb` | {'int': 2325} |
| `tmpfsOtherKb` | {'int': 2325} |
| `tmpfsRunKb` | {'int': 2325} |
| `tmpfsRunUserKb` | {'int': 2325} |
| `tmpfsTailnetKb` | {'int': 2325} |
| `tmpfsTotalUsedKb` | {'int': 2325} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2325} |
| `boundedLogPssKb` | {'int': 2325} |
| `boxNodeOtherPssKb` | {'int': 2325} |
| `boxSystemPssKb` | {'int': 2325} |
| `cookiePersistPssKb` | {'int': 2325} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2325} |
| `desktopOtherPssKb` | {'int': 2325} |
| `egressTunnelPssKb` | {'int': 2325} |
| `execDaemonPrimaryPssKb` | {'int': 2325} |
| `execDaemonWindowProcesses` | {'int': 2325} |
| `execDaemonWindowPssKb` | {'int': 2325} |
| `exitWatchPssKb` | {'int': 2325} |
| `kind` | {'str': 2325} |
| `memoryTuning` | {'bool': 2325} |
| `memoryWatchPssKb` | {'int': 2325} |
| `picomPssKb` | {'int': 2325} |
| `playwrightServerPssKb` | {'int': 2325} |
| `playwrightWorkerPssKb` | {'int': 2325} |
| `sandHostPssKb` | {'int': 2325} |
| `sessionSyncPssKb` | {'int': 2325} |
| `storeFusePssKb` | {'int': 2325} |
| `supervisorPssKb` | {'int': 2325} |
| `systemdJournaldPssKb` | {'int': 2325} |
| `systemdOtherPssKb` | {'int': 2325} |
| `trustAnchorsPssKb` | {'int': 2325} |
| `uaGovernorPssKb` | {'int': 2325} |
| `unrecognizedNodeProcesses` | {'int': 2325} |
| `unrecognizedNodePssKb` | {'int': 2325} |
| `unrecognizedOtherPssKb` | {'int': 2325} |
| `webBotAuthPssKb` | {'int': 2325} |
| `websockifyPssKb` | {'int': 2325} |
| `windowRouterPssKb` | {'int': 2325} |
| `x11vncPssKb` | {'int': 2325} |
| `xfcePanelPssKb` | {'int': 2325} |
| `xfwm4PssKb` | {'int': 2325} |
| `xvfbPssKb` | {'int': 2325} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 458} |
| `kind` | {'str': 458} |
| `source` | {'str': 458} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2325 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
