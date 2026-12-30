# sandbox_telemetry_parse — 2026-12-30 02:43:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2435490 lines=3461
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1572 |
| `process_role_sample` | 1572 |
| `store_fuse_start` | 309 |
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
| `chromeBrowserPssKb` | {'int': 1572} |
| `chromeGpuPssKb` | {'int': 1572} |
| `chromeOtherPssKb` | {'int': 1572} |
| `chromeProcesses` | {'int': 1572} |
| `chromeProfiles` | {'int': 1572} |
| `chromeRendererMaxPssKb` | {'int': 1572} |
| `chromeRendererPssKb` | {'int': 1572} |
| `chromeRenderers` | {'int': 1572} |
| `chromeTabs` | {'int': 1572} |
| `chromeTabsProbedProfiles` | {'int': 1572} |
| `chromeUtilityPssKb` | {'int': 1572} |
| `desktopPssKb` | {'int': 1572} |
| `hostPssKb` | {'int': 1572} |
| `initMode` | {'str': 1572} |
| `kind` | {'str': 1572} |
| `memAvailableKb` | {'int': 1572} |
| `memTotalKb` | {'int': 1572} |
| `memoryTuning` | {'bool': 1572} |
| `otherPssKb` | {'int': 1572} |
| `processes` | {'int': 1572} |
| `pssFallbackProcesses` | {'int': 1572} |
| `pssShmemKb` | {'int': 1572} |
| `shmemKb` | {'int': 1572} |
| `systemdProcesses` | {'int': 1572} |
| `systemdPssKb` | {'int': 1572} |
| `tmpfsDevShmKb` | {'int': 1572} |
| `tmpfsOtherKb` | {'int': 1572} |
| `tmpfsRunKb` | {'int': 1572} |
| `tmpfsRunUserKb` | {'int': 1572} |
| `tmpfsTailnetKb` | {'int': 1572} |
| `tmpfsTotalUsedKb` | {'int': 1572} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1572} |
| `boundedLogPssKb` | {'int': 1572} |
| `boxNodeOtherPssKb` | {'int': 1572} |
| `boxSystemPssKb` | {'int': 1572} |
| `cookiePersistPssKb` | {'int': 1572} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1572} |
| `desktopOtherPssKb` | {'int': 1572} |
| `egressTunnelPssKb` | {'int': 1572} |
| `execDaemonPrimaryPssKb` | {'int': 1572} |
| `execDaemonWindowProcesses` | {'int': 1572} |
| `execDaemonWindowPssKb` | {'int': 1572} |
| `exitWatchPssKb` | {'int': 1572} |
| `kind` | {'str': 1572} |
| `memoryTuning` | {'bool': 1572} |
| `memoryWatchPssKb` | {'int': 1572} |
| `picomPssKb` | {'int': 1572} |
| `playwrightServerPssKb` | {'int': 1572} |
| `playwrightWorkerPssKb` | {'int': 1572} |
| `sandHostPssKb` | {'int': 1572} |
| `sessionSyncPssKb` | {'int': 1572} |
| `storeFusePssKb` | {'int': 1572} |
| `supervisorPssKb` | {'int': 1572} |
| `systemdJournaldPssKb` | {'int': 1572} |
| `systemdOtherPssKb` | {'int': 1572} |
| `trustAnchorsPssKb` | {'int': 1572} |
| `uaGovernorPssKb` | {'int': 1572} |
| `unrecognizedNodeProcesses` | {'int': 1572} |
| `unrecognizedNodePssKb` | {'int': 1572} |
| `unrecognizedOtherPssKb` | {'int': 1572} |
| `webBotAuthPssKb` | {'int': 1572} |
| `websockifyPssKb` | {'int': 1572} |
| `windowRouterPssKb` | {'int': 1572} |
| `x11vncPssKb` | {'int': 1572} |
| `xfcePanelPssKb` | {'int': 1572} |
| `xfwm4PssKb` | {'int': 1572} |
| `xvfbPssKb` | {'int': 1572} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 309} |
| `kind` | {'str': 309} |
| `source` | {'str': 309} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1572 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
