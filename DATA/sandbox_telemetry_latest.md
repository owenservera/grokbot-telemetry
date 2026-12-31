# sandbox_telemetry_parse — 2026-12-31 21:24:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5209607 lines=7431
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3361 |
| `process_role_sample` | 3361 |
| `store_fuse_start` | 697 |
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
| `chromeBrowserPssKb` | {'int': 3361} |
| `chromeGpuPssKb` | {'int': 3361} |
| `chromeOtherPssKb` | {'int': 3361} |
| `chromeProcesses` | {'int': 3361} |
| `chromeProfiles` | {'int': 3361} |
| `chromeRendererMaxPssKb` | {'int': 3361} |
| `chromeRendererPssKb` | {'int': 3361} |
| `chromeRenderers` | {'int': 3361} |
| `chromeTabs` | {'int': 3361} |
| `chromeTabsProbedProfiles` | {'int': 3361} |
| `chromeUtilityPssKb` | {'int': 3361} |
| `desktopPssKb` | {'int': 3361} |
| `hostPssKb` | {'int': 3361} |
| `initMode` | {'str': 3361} |
| `kind` | {'str': 3361} |
| `memAvailableKb` | {'int': 3361} |
| `memTotalKb` | {'int': 3361} |
| `memoryTuning` | {'bool': 3361} |
| `otherPssKb` | {'int': 3361} |
| `processes` | {'int': 3361} |
| `pssFallbackProcesses` | {'int': 3361} |
| `pssShmemKb` | {'int': 3361} |
| `shmemKb` | {'int': 3361} |
| `systemdProcesses` | {'int': 3361} |
| `systemdPssKb` | {'int': 3361} |
| `tmpfsDevShmKb` | {'int': 3361} |
| `tmpfsOtherKb` | {'int': 3361} |
| `tmpfsRunKb` | {'int': 3361} |
| `tmpfsRunUserKb` | {'int': 3361} |
| `tmpfsTailnetKb` | {'int': 3361} |
| `tmpfsTotalUsedKb` | {'int': 3361} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3361} |
| `boundedLogPssKb` | {'int': 3361} |
| `boxNodeOtherPssKb` | {'int': 3361} |
| `boxSystemPssKb` | {'int': 3361} |
| `cookiePersistPssKb` | {'int': 3361} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3361} |
| `desktopOtherPssKb` | {'int': 3361} |
| `egressTunnelPssKb` | {'int': 3361} |
| `execDaemonPrimaryPssKb` | {'int': 3361} |
| `execDaemonWindowProcesses` | {'int': 3361} |
| `execDaemonWindowPssKb` | {'int': 3361} |
| `exitWatchPssKb` | {'int': 3361} |
| `kind` | {'str': 3361} |
| `memoryTuning` | {'bool': 3361} |
| `memoryWatchPssKb` | {'int': 3361} |
| `picomPssKb` | {'int': 3361} |
| `playwrightServerPssKb` | {'int': 3361} |
| `playwrightWorkerPssKb` | {'int': 3361} |
| `sandHostPssKb` | {'int': 3361} |
| `sessionSyncPssKb` | {'int': 3361} |
| `storeFusePssKb` | {'int': 3361} |
| `supervisorPssKb` | {'int': 3361} |
| `systemdJournaldPssKb` | {'int': 3361} |
| `systemdOtherPssKb` | {'int': 3361} |
| `trustAnchorsPssKb` | {'int': 3361} |
| `uaGovernorPssKb` | {'int': 3361} |
| `unrecognizedNodeProcesses` | {'int': 3361} |
| `unrecognizedNodePssKb` | {'int': 3361} |
| `unrecognizedOtherPssKb` | {'int': 3361} |
| `webBotAuthPssKb` | {'int': 3361} |
| `websockifyPssKb` | {'int': 3361} |
| `windowRouterPssKb` | {'int': 3361} |
| `x11vncPssKb` | {'int': 3361} |
| `xfcePanelPssKb` | {'int': 3361} |
| `xfwm4PssKb` | {'int': 3361} |
| `xvfbPssKb` | {'int': 3361} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 697} |
| `kind` | {'str': 697} |
| `source` | {'str': 697} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3361 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
