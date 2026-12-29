# sandbox_telemetry_parse — 2026-12-29 22:22:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2148984 lines=3055
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1387 |
| `process_role_sample` | 1387 |
| `store_fuse_start` | 273 |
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
| `chromeBrowserPssKb` | {'int': 1387} |
| `chromeGpuPssKb` | {'int': 1387} |
| `chromeOtherPssKb` | {'int': 1387} |
| `chromeProcesses` | {'int': 1387} |
| `chromeProfiles` | {'int': 1387} |
| `chromeRendererMaxPssKb` | {'int': 1387} |
| `chromeRendererPssKb` | {'int': 1387} |
| `chromeRenderers` | {'int': 1387} |
| `chromeTabs` | {'int': 1387} |
| `chromeTabsProbedProfiles` | {'int': 1387} |
| `chromeUtilityPssKb` | {'int': 1387} |
| `desktopPssKb` | {'int': 1387} |
| `hostPssKb` | {'int': 1387} |
| `initMode` | {'str': 1387} |
| `kind` | {'str': 1387} |
| `memAvailableKb` | {'int': 1387} |
| `memTotalKb` | {'int': 1387} |
| `memoryTuning` | {'bool': 1387} |
| `otherPssKb` | {'int': 1387} |
| `processes` | {'int': 1387} |
| `pssFallbackProcesses` | {'int': 1387} |
| `pssShmemKb` | {'int': 1387} |
| `shmemKb` | {'int': 1387} |
| `systemdProcesses` | {'int': 1387} |
| `systemdPssKb` | {'int': 1387} |
| `tmpfsDevShmKb` | {'int': 1387} |
| `tmpfsOtherKb` | {'int': 1387} |
| `tmpfsRunKb` | {'int': 1387} |
| `tmpfsRunUserKb` | {'int': 1387} |
| `tmpfsTailnetKb` | {'int': 1387} |
| `tmpfsTotalUsedKb` | {'int': 1387} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1387} |
| `boundedLogPssKb` | {'int': 1387} |
| `boxNodeOtherPssKb` | {'int': 1387} |
| `boxSystemPssKb` | {'int': 1387} |
| `cookiePersistPssKb` | {'int': 1387} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1387} |
| `desktopOtherPssKb` | {'int': 1387} |
| `egressTunnelPssKb` | {'int': 1387} |
| `execDaemonPrimaryPssKb` | {'int': 1387} |
| `execDaemonWindowProcesses` | {'int': 1387} |
| `execDaemonWindowPssKb` | {'int': 1387} |
| `exitWatchPssKb` | {'int': 1387} |
| `kind` | {'str': 1387} |
| `memoryTuning` | {'bool': 1387} |
| `memoryWatchPssKb` | {'int': 1387} |
| `picomPssKb` | {'int': 1387} |
| `playwrightServerPssKb` | {'int': 1387} |
| `playwrightWorkerPssKb` | {'int': 1387} |
| `sandHostPssKb` | {'int': 1387} |
| `sessionSyncPssKb` | {'int': 1387} |
| `storeFusePssKb` | {'int': 1387} |
| `supervisorPssKb` | {'int': 1387} |
| `systemdJournaldPssKb` | {'int': 1387} |
| `systemdOtherPssKb` | {'int': 1387} |
| `trustAnchorsPssKb` | {'int': 1387} |
| `uaGovernorPssKb` | {'int': 1387} |
| `unrecognizedNodeProcesses` | {'int': 1387} |
| `unrecognizedNodePssKb` | {'int': 1387} |
| `unrecognizedOtherPssKb` | {'int': 1387} |
| `webBotAuthPssKb` | {'int': 1387} |
| `websockifyPssKb` | {'int': 1387} |
| `windowRouterPssKb` | {'int': 1387} |
| `x11vncPssKb` | {'int': 1387} |
| `xfcePanelPssKb` | {'int': 1387} |
| `xfwm4PssKb` | {'int': 1387} |
| `xvfbPssKb` | {'int': 1387} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 273} |
| `kind` | {'str': 273} |
| `source` | {'str': 273} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1387 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
