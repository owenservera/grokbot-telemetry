# sandbox_telemetry_parse — 2026-12-31 00:34:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3884473 lines=5523
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2507 |
| `process_role_sample` | 2507 |
| `store_fuse_start` | 497 |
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
| `chromeBrowserPssKb` | {'int': 2507} |
| `chromeGpuPssKb` | {'int': 2507} |
| `chromeOtherPssKb` | {'int': 2507} |
| `chromeProcesses` | {'int': 2507} |
| `chromeProfiles` | {'int': 2507} |
| `chromeRendererMaxPssKb` | {'int': 2507} |
| `chromeRendererPssKb` | {'int': 2507} |
| `chromeRenderers` | {'int': 2507} |
| `chromeTabs` | {'int': 2507} |
| `chromeTabsProbedProfiles` | {'int': 2507} |
| `chromeUtilityPssKb` | {'int': 2507} |
| `desktopPssKb` | {'int': 2507} |
| `hostPssKb` | {'int': 2507} |
| `initMode` | {'str': 2507} |
| `kind` | {'str': 2507} |
| `memAvailableKb` | {'int': 2507} |
| `memTotalKb` | {'int': 2507} |
| `memoryTuning` | {'bool': 2507} |
| `otherPssKb` | {'int': 2507} |
| `processes` | {'int': 2507} |
| `pssFallbackProcesses` | {'int': 2507} |
| `pssShmemKb` | {'int': 2507} |
| `shmemKb` | {'int': 2507} |
| `systemdProcesses` | {'int': 2507} |
| `systemdPssKb` | {'int': 2507} |
| `tmpfsDevShmKb` | {'int': 2507} |
| `tmpfsOtherKb` | {'int': 2507} |
| `tmpfsRunKb` | {'int': 2507} |
| `tmpfsRunUserKb` | {'int': 2507} |
| `tmpfsTailnetKb` | {'int': 2507} |
| `tmpfsTotalUsedKb` | {'int': 2507} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2507} |
| `boundedLogPssKb` | {'int': 2507} |
| `boxNodeOtherPssKb` | {'int': 2507} |
| `boxSystemPssKb` | {'int': 2507} |
| `cookiePersistPssKb` | {'int': 2507} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2507} |
| `desktopOtherPssKb` | {'int': 2507} |
| `egressTunnelPssKb` | {'int': 2507} |
| `execDaemonPrimaryPssKb` | {'int': 2507} |
| `execDaemonWindowProcesses` | {'int': 2507} |
| `execDaemonWindowPssKb` | {'int': 2507} |
| `exitWatchPssKb` | {'int': 2507} |
| `kind` | {'str': 2507} |
| `memoryTuning` | {'bool': 2507} |
| `memoryWatchPssKb` | {'int': 2507} |
| `picomPssKb` | {'int': 2507} |
| `playwrightServerPssKb` | {'int': 2507} |
| `playwrightWorkerPssKb` | {'int': 2507} |
| `sandHostPssKb` | {'int': 2507} |
| `sessionSyncPssKb` | {'int': 2507} |
| `storeFusePssKb` | {'int': 2507} |
| `supervisorPssKb` | {'int': 2507} |
| `systemdJournaldPssKb` | {'int': 2507} |
| `systemdOtherPssKb` | {'int': 2507} |
| `trustAnchorsPssKb` | {'int': 2507} |
| `uaGovernorPssKb` | {'int': 2507} |
| `unrecognizedNodeProcesses` | {'int': 2507} |
| `unrecognizedNodePssKb` | {'int': 2507} |
| `unrecognizedOtherPssKb` | {'int': 2507} |
| `webBotAuthPssKb` | {'int': 2507} |
| `websockifyPssKb` | {'int': 2507} |
| `windowRouterPssKb` | {'int': 2507} |
| `x11vncPssKb` | {'int': 2507} |
| `xfcePanelPssKb` | {'int': 2507} |
| `xfwm4PssKb` | {'int': 2507} |
| `xvfbPssKb` | {'int': 2507} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 497} |
| `kind` | {'str': 497} |
| `source` | {'str': 497} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2507 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
