# sandbox_telemetry_parse — 2026-12-28 22:40:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=560248 lines=807
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 361 |
| `process_role_sample` | 361 |
| `store_fuse_start` | 77 |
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
| `chromeBrowserPssKb` | {'int': 361} |
| `chromeGpuPssKb` | {'int': 361} |
| `chromeOtherPssKb` | {'int': 361} |
| `chromeProcesses` | {'int': 361} |
| `chromeProfiles` | {'int': 361} |
| `chromeRendererMaxPssKb` | {'int': 361} |
| `chromeRendererPssKb` | {'int': 361} |
| `chromeRenderers` | {'int': 361} |
| `chromeTabs` | {'int': 361} |
| `chromeTabsProbedProfiles` | {'int': 361} |
| `chromeUtilityPssKb` | {'int': 361} |
| `desktopPssKb` | {'int': 361} |
| `hostPssKb` | {'int': 361} |
| `initMode` | {'str': 361} |
| `kind` | {'str': 361} |
| `memAvailableKb` | {'int': 361} |
| `memTotalKb` | {'int': 361} |
| `memoryTuning` | {'bool': 361} |
| `otherPssKb` | {'int': 361} |
| `processes` | {'int': 361} |
| `pssFallbackProcesses` | {'int': 361} |
| `pssShmemKb` | {'int': 361} |
| `shmemKb` | {'int': 361} |
| `systemdProcesses` | {'int': 361} |
| `systemdPssKb` | {'int': 361} |
| `tmpfsDevShmKb` | {'int': 361} |
| `tmpfsOtherKb` | {'int': 361} |
| `tmpfsRunKb` | {'int': 361} |
| `tmpfsRunUserKb` | {'int': 361} |
| `tmpfsTailnetKb` | {'int': 361} |
| `tmpfsTotalUsedKb` | {'int': 361} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 361} |
| `boundedLogPssKb` | {'int': 361} |
| `boxNodeOtherPssKb` | {'int': 361} |
| `boxSystemPssKb` | {'int': 361} |
| `cookiePersistPssKb` | {'int': 361} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 361} |
| `desktopOtherPssKb` | {'int': 361} |
| `egressTunnelPssKb` | {'int': 361} |
| `execDaemonPrimaryPssKb` | {'int': 361} |
| `execDaemonWindowProcesses` | {'int': 361} |
| `execDaemonWindowPssKb` | {'int': 361} |
| `exitWatchPssKb` | {'int': 361} |
| `kind` | {'str': 361} |
| `memoryTuning` | {'bool': 361} |
| `memoryWatchPssKb` | {'int': 361} |
| `picomPssKb` | {'int': 361} |
| `playwrightServerPssKb` | {'int': 361} |
| `playwrightWorkerPssKb` | {'int': 361} |
| `sandHostPssKb` | {'int': 361} |
| `sessionSyncPssKb` | {'int': 361} |
| `storeFusePssKb` | {'int': 361} |
| `supervisorPssKb` | {'int': 361} |
| `systemdJournaldPssKb` | {'int': 361} |
| `systemdOtherPssKb` | {'int': 361} |
| `trustAnchorsPssKb` | {'int': 361} |
| `uaGovernorPssKb` | {'int': 361} |
| `unrecognizedNodeProcesses` | {'int': 361} |
| `unrecognizedNodePssKb` | {'int': 361} |
| `unrecognizedOtherPssKb` | {'int': 361} |
| `webBotAuthPssKb` | {'int': 361} |
| `websockifyPssKb` | {'int': 361} |
| `windowRouterPssKb` | {'int': 361} |
| `x11vncPssKb` | {'int': 361} |
| `xfcePanelPssKb` | {'int': 361} |
| `xfwm4PssKb` | {'int': 361} |
| `xvfbPssKb` | {'int': 361} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 77} |
| `kind` | {'str': 77} |
| `source` | {'str': 77} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=361 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
