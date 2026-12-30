# sandbox_telemetry_parse — 2026-12-30 19:45:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3560190 lines=5058
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2298 |
| `process_role_sample` | 2298 |
| `store_fuse_start` | 454 |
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
| `chromeBrowserPssKb` | {'int': 2298} |
| `chromeGpuPssKb` | {'int': 2298} |
| `chromeOtherPssKb` | {'int': 2298} |
| `chromeProcesses` | {'int': 2298} |
| `chromeProfiles` | {'int': 2298} |
| `chromeRendererMaxPssKb` | {'int': 2298} |
| `chromeRendererPssKb` | {'int': 2298} |
| `chromeRenderers` | {'int': 2298} |
| `chromeTabs` | {'int': 2298} |
| `chromeTabsProbedProfiles` | {'int': 2298} |
| `chromeUtilityPssKb` | {'int': 2298} |
| `desktopPssKb` | {'int': 2298} |
| `hostPssKb` | {'int': 2298} |
| `initMode` | {'str': 2298} |
| `kind` | {'str': 2298} |
| `memAvailableKb` | {'int': 2298} |
| `memTotalKb` | {'int': 2298} |
| `memoryTuning` | {'bool': 2298} |
| `otherPssKb` | {'int': 2298} |
| `processes` | {'int': 2298} |
| `pssFallbackProcesses` | {'int': 2298} |
| `pssShmemKb` | {'int': 2298} |
| `shmemKb` | {'int': 2298} |
| `systemdProcesses` | {'int': 2298} |
| `systemdPssKb` | {'int': 2298} |
| `tmpfsDevShmKb` | {'int': 2298} |
| `tmpfsOtherKb` | {'int': 2298} |
| `tmpfsRunKb` | {'int': 2298} |
| `tmpfsRunUserKb` | {'int': 2298} |
| `tmpfsTailnetKb` | {'int': 2298} |
| `tmpfsTotalUsedKb` | {'int': 2298} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2298} |
| `boundedLogPssKb` | {'int': 2298} |
| `boxNodeOtherPssKb` | {'int': 2298} |
| `boxSystemPssKb` | {'int': 2298} |
| `cookiePersistPssKb` | {'int': 2298} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2298} |
| `desktopOtherPssKb` | {'int': 2298} |
| `egressTunnelPssKb` | {'int': 2298} |
| `execDaemonPrimaryPssKb` | {'int': 2298} |
| `execDaemonWindowProcesses` | {'int': 2298} |
| `execDaemonWindowPssKb` | {'int': 2298} |
| `exitWatchPssKb` | {'int': 2298} |
| `kind` | {'str': 2298} |
| `memoryTuning` | {'bool': 2298} |
| `memoryWatchPssKb` | {'int': 2298} |
| `picomPssKb` | {'int': 2298} |
| `playwrightServerPssKb` | {'int': 2298} |
| `playwrightWorkerPssKb` | {'int': 2298} |
| `sandHostPssKb` | {'int': 2298} |
| `sessionSyncPssKb` | {'int': 2298} |
| `storeFusePssKb` | {'int': 2298} |
| `supervisorPssKb` | {'int': 2298} |
| `systemdJournaldPssKb` | {'int': 2298} |
| `systemdOtherPssKb` | {'int': 2298} |
| `trustAnchorsPssKb` | {'int': 2298} |
| `uaGovernorPssKb` | {'int': 2298} |
| `unrecognizedNodeProcesses` | {'int': 2298} |
| `unrecognizedNodePssKb` | {'int': 2298} |
| `unrecognizedOtherPssKb` | {'int': 2298} |
| `webBotAuthPssKb` | {'int': 2298} |
| `websockifyPssKb` | {'int': 2298} |
| `windowRouterPssKb` | {'int': 2298} |
| `x11vncPssKb` | {'int': 2298} |
| `xfcePanelPssKb` | {'int': 2298} |
| `xfwm4PssKb` | {'int': 2298} |
| `xvfbPssKb` | {'int': 2298} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 454} |
| `kind` | {'str': 454} |
| `source` | {'str': 454} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2298 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
