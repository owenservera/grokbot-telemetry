# sandbox_telemetry_parse — 2026-12-30 07:40:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2783402 lines=3945
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1796 |
| `process_role_sample` | 1796 |
| `store_fuse_start` | 345 |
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
| `chromeBrowserPssKb` | {'int': 1796} |
| `chromeGpuPssKb` | {'int': 1796} |
| `chromeOtherPssKb` | {'int': 1796} |
| `chromeProcesses` | {'int': 1796} |
| `chromeProfiles` | {'int': 1796} |
| `chromeRendererMaxPssKb` | {'int': 1796} |
| `chromeRendererPssKb` | {'int': 1796} |
| `chromeRenderers` | {'int': 1796} |
| `chromeTabs` | {'int': 1796} |
| `chromeTabsProbedProfiles` | {'int': 1796} |
| `chromeUtilityPssKb` | {'int': 1796} |
| `desktopPssKb` | {'int': 1796} |
| `hostPssKb` | {'int': 1796} |
| `initMode` | {'str': 1796} |
| `kind` | {'str': 1796} |
| `memAvailableKb` | {'int': 1796} |
| `memTotalKb` | {'int': 1796} |
| `memoryTuning` | {'bool': 1796} |
| `otherPssKb` | {'int': 1796} |
| `processes` | {'int': 1796} |
| `pssFallbackProcesses` | {'int': 1796} |
| `pssShmemKb` | {'int': 1796} |
| `shmemKb` | {'int': 1796} |
| `systemdProcesses` | {'int': 1796} |
| `systemdPssKb` | {'int': 1796} |
| `tmpfsDevShmKb` | {'int': 1796} |
| `tmpfsOtherKb` | {'int': 1796} |
| `tmpfsRunKb` | {'int': 1796} |
| `tmpfsRunUserKb` | {'int': 1796} |
| `tmpfsTailnetKb` | {'int': 1796} |
| `tmpfsTotalUsedKb` | {'int': 1796} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1796} |
| `boundedLogPssKb` | {'int': 1796} |
| `boxNodeOtherPssKb` | {'int': 1796} |
| `boxSystemPssKb` | {'int': 1796} |
| `cookiePersistPssKb` | {'int': 1796} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1796} |
| `desktopOtherPssKb` | {'int': 1796} |
| `egressTunnelPssKb` | {'int': 1796} |
| `execDaemonPrimaryPssKb` | {'int': 1796} |
| `execDaemonWindowProcesses` | {'int': 1796} |
| `execDaemonWindowPssKb` | {'int': 1796} |
| `exitWatchPssKb` | {'int': 1796} |
| `kind` | {'str': 1796} |
| `memoryTuning` | {'bool': 1796} |
| `memoryWatchPssKb` | {'int': 1796} |
| `picomPssKb` | {'int': 1796} |
| `playwrightServerPssKb` | {'int': 1796} |
| `playwrightWorkerPssKb` | {'int': 1796} |
| `sandHostPssKb` | {'int': 1796} |
| `sessionSyncPssKb` | {'int': 1796} |
| `storeFusePssKb` | {'int': 1796} |
| `supervisorPssKb` | {'int': 1796} |
| `systemdJournaldPssKb` | {'int': 1796} |
| `systemdOtherPssKb` | {'int': 1796} |
| `trustAnchorsPssKb` | {'int': 1796} |
| `uaGovernorPssKb` | {'int': 1796} |
| `unrecognizedNodeProcesses` | {'int': 1796} |
| `unrecognizedNodePssKb` | {'int': 1796} |
| `unrecognizedOtherPssKb` | {'int': 1796} |
| `webBotAuthPssKb` | {'int': 1796} |
| `websockifyPssKb` | {'int': 1796} |
| `windowRouterPssKb` | {'int': 1796} |
| `x11vncPssKb` | {'int': 1796} |
| `xfcePanelPssKb` | {'int': 1796} |
| `xfwm4PssKb` | {'int': 1796} |
| `xvfbPssKb` | {'int': 1796} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 345} |
| `kind` | {'str': 345} |
| `source` | {'str': 345} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1796 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
