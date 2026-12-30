# sandbox_telemetry_parse — 2026-12-31 00:58:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3909174 lines=5557
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2523 |
| `process_role_sample` | 2523 |
| `store_fuse_start` | 499 |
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
| `chromeBrowserPssKb` | {'int': 2523} |
| `chromeGpuPssKb` | {'int': 2523} |
| `chromeOtherPssKb` | {'int': 2523} |
| `chromeProcesses` | {'int': 2523} |
| `chromeProfiles` | {'int': 2523} |
| `chromeRendererMaxPssKb` | {'int': 2523} |
| `chromeRendererPssKb` | {'int': 2523} |
| `chromeRenderers` | {'int': 2523} |
| `chromeTabs` | {'int': 2523} |
| `chromeTabsProbedProfiles` | {'int': 2523} |
| `chromeUtilityPssKb` | {'int': 2523} |
| `desktopPssKb` | {'int': 2523} |
| `hostPssKb` | {'int': 2523} |
| `initMode` | {'str': 2523} |
| `kind` | {'str': 2523} |
| `memAvailableKb` | {'int': 2523} |
| `memTotalKb` | {'int': 2523} |
| `memoryTuning` | {'bool': 2523} |
| `otherPssKb` | {'int': 2523} |
| `processes` | {'int': 2523} |
| `pssFallbackProcesses` | {'int': 2523} |
| `pssShmemKb` | {'int': 2523} |
| `shmemKb` | {'int': 2523} |
| `systemdProcesses` | {'int': 2523} |
| `systemdPssKb` | {'int': 2523} |
| `tmpfsDevShmKb` | {'int': 2523} |
| `tmpfsOtherKb` | {'int': 2523} |
| `tmpfsRunKb` | {'int': 2523} |
| `tmpfsRunUserKb` | {'int': 2523} |
| `tmpfsTailnetKb` | {'int': 2523} |
| `tmpfsTotalUsedKb` | {'int': 2523} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2523} |
| `boundedLogPssKb` | {'int': 2523} |
| `boxNodeOtherPssKb` | {'int': 2523} |
| `boxSystemPssKb` | {'int': 2523} |
| `cookiePersistPssKb` | {'int': 2523} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2523} |
| `desktopOtherPssKb` | {'int': 2523} |
| `egressTunnelPssKb` | {'int': 2523} |
| `execDaemonPrimaryPssKb` | {'int': 2523} |
| `execDaemonWindowProcesses` | {'int': 2523} |
| `execDaemonWindowPssKb` | {'int': 2523} |
| `exitWatchPssKb` | {'int': 2523} |
| `kind` | {'str': 2523} |
| `memoryTuning` | {'bool': 2523} |
| `memoryWatchPssKb` | {'int': 2523} |
| `picomPssKb` | {'int': 2523} |
| `playwrightServerPssKb` | {'int': 2523} |
| `playwrightWorkerPssKb` | {'int': 2523} |
| `sandHostPssKb` | {'int': 2523} |
| `sessionSyncPssKb` | {'int': 2523} |
| `storeFusePssKb` | {'int': 2523} |
| `supervisorPssKb` | {'int': 2523} |
| `systemdJournaldPssKb` | {'int': 2523} |
| `systemdOtherPssKb` | {'int': 2523} |
| `trustAnchorsPssKb` | {'int': 2523} |
| `uaGovernorPssKb` | {'int': 2523} |
| `unrecognizedNodeProcesses` | {'int': 2523} |
| `unrecognizedNodePssKb` | {'int': 2523} |
| `unrecognizedOtherPssKb` | {'int': 2523} |
| `webBotAuthPssKb` | {'int': 2523} |
| `websockifyPssKb` | {'int': 2523} |
| `windowRouterPssKb` | {'int': 2523} |
| `x11vncPssKb` | {'int': 2523} |
| `xfcePanelPssKb` | {'int': 2523} |
| `xfwm4PssKb` | {'int': 2523} |
| `xvfbPssKb` | {'int': 2523} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 499} |
| `kind` | {'str': 499} |
| `source` | {'str': 499} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2523 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
