# sandbox_telemetry_parse — 2026-12-30 17:48:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3440897 lines=4888
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2221 |
| `process_role_sample` | 2221 |
| `store_fuse_start` | 438 |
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
| `chromeBrowserPssKb` | {'int': 2221} |
| `chromeGpuPssKb` | {'int': 2221} |
| `chromeOtherPssKb` | {'int': 2221} |
| `chromeProcesses` | {'int': 2221} |
| `chromeProfiles` | {'int': 2221} |
| `chromeRendererMaxPssKb` | {'int': 2221} |
| `chromeRendererPssKb` | {'int': 2221} |
| `chromeRenderers` | {'int': 2221} |
| `chromeTabs` | {'int': 2221} |
| `chromeTabsProbedProfiles` | {'int': 2221} |
| `chromeUtilityPssKb` | {'int': 2221} |
| `desktopPssKb` | {'int': 2221} |
| `hostPssKb` | {'int': 2221} |
| `initMode` | {'str': 2221} |
| `kind` | {'str': 2221} |
| `memAvailableKb` | {'int': 2221} |
| `memTotalKb` | {'int': 2221} |
| `memoryTuning` | {'bool': 2221} |
| `otherPssKb` | {'int': 2221} |
| `processes` | {'int': 2221} |
| `pssFallbackProcesses` | {'int': 2221} |
| `pssShmemKb` | {'int': 2221} |
| `shmemKb` | {'int': 2221} |
| `systemdProcesses` | {'int': 2221} |
| `systemdPssKb` | {'int': 2221} |
| `tmpfsDevShmKb` | {'int': 2221} |
| `tmpfsOtherKb` | {'int': 2221} |
| `tmpfsRunKb` | {'int': 2221} |
| `tmpfsRunUserKb` | {'int': 2221} |
| `tmpfsTailnetKb` | {'int': 2221} |
| `tmpfsTotalUsedKb` | {'int': 2221} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2221} |
| `boundedLogPssKb` | {'int': 2221} |
| `boxNodeOtherPssKb` | {'int': 2221} |
| `boxSystemPssKb` | {'int': 2221} |
| `cookiePersistPssKb` | {'int': 2221} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2221} |
| `desktopOtherPssKb` | {'int': 2221} |
| `egressTunnelPssKb` | {'int': 2221} |
| `execDaemonPrimaryPssKb` | {'int': 2221} |
| `execDaemonWindowProcesses` | {'int': 2221} |
| `execDaemonWindowPssKb` | {'int': 2221} |
| `exitWatchPssKb` | {'int': 2221} |
| `kind` | {'str': 2221} |
| `memoryTuning` | {'bool': 2221} |
| `memoryWatchPssKb` | {'int': 2221} |
| `picomPssKb` | {'int': 2221} |
| `playwrightServerPssKb` | {'int': 2221} |
| `playwrightWorkerPssKb` | {'int': 2221} |
| `sandHostPssKb` | {'int': 2221} |
| `sessionSyncPssKb` | {'int': 2221} |
| `storeFusePssKb` | {'int': 2221} |
| `supervisorPssKb` | {'int': 2221} |
| `systemdJournaldPssKb` | {'int': 2221} |
| `systemdOtherPssKb` | {'int': 2221} |
| `trustAnchorsPssKb` | {'int': 2221} |
| `uaGovernorPssKb` | {'int': 2221} |
| `unrecognizedNodeProcesses` | {'int': 2221} |
| `unrecognizedNodePssKb` | {'int': 2221} |
| `unrecognizedOtherPssKb` | {'int': 2221} |
| `webBotAuthPssKb` | {'int': 2221} |
| `websockifyPssKb` | {'int': 2221} |
| `windowRouterPssKb` | {'int': 2221} |
| `x11vncPssKb` | {'int': 2221} |
| `xfcePanelPssKb` | {'int': 2221} |
| `xfwm4PssKb` | {'int': 2221} |
| `xvfbPssKb` | {'int': 2221} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 438} |
| `kind` | {'str': 438} |
| `source` | {'str': 438} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2221 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
