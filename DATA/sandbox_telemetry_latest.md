# sandbox_telemetry_parse — 2026-12-29 12:03:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1466236 lines=2089
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 946 |
| `process_role_sample` | 946 |
| `store_fuse_start` | 189 |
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
| `chromeBrowserPssKb` | {'int': 946} |
| `chromeGpuPssKb` | {'int': 946} |
| `chromeOtherPssKb` | {'int': 946} |
| `chromeProcesses` | {'int': 946} |
| `chromeProfiles` | {'int': 946} |
| `chromeRendererMaxPssKb` | {'int': 946} |
| `chromeRendererPssKb` | {'int': 946} |
| `chromeRenderers` | {'int': 946} |
| `chromeTabs` | {'int': 946} |
| `chromeTabsProbedProfiles` | {'int': 946} |
| `chromeUtilityPssKb` | {'int': 946} |
| `desktopPssKb` | {'int': 946} |
| `hostPssKb` | {'int': 946} |
| `initMode` | {'str': 946} |
| `kind` | {'str': 946} |
| `memAvailableKb` | {'int': 946} |
| `memTotalKb` | {'int': 946} |
| `memoryTuning` | {'bool': 946} |
| `otherPssKb` | {'int': 946} |
| `processes` | {'int': 946} |
| `pssFallbackProcesses` | {'int': 946} |
| `pssShmemKb` | {'int': 946} |
| `shmemKb` | {'int': 946} |
| `systemdProcesses` | {'int': 946} |
| `systemdPssKb` | {'int': 946} |
| `tmpfsDevShmKb` | {'int': 946} |
| `tmpfsOtherKb` | {'int': 946} |
| `tmpfsRunKb` | {'int': 946} |
| `tmpfsRunUserKb` | {'int': 946} |
| `tmpfsTailnetKb` | {'int': 946} |
| `tmpfsTotalUsedKb` | {'int': 946} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 946} |
| `boundedLogPssKb` | {'int': 946} |
| `boxNodeOtherPssKb` | {'int': 946} |
| `boxSystemPssKb` | {'int': 946} |
| `cookiePersistPssKb` | {'int': 946} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 946} |
| `desktopOtherPssKb` | {'int': 946} |
| `egressTunnelPssKb` | {'int': 946} |
| `execDaemonPrimaryPssKb` | {'int': 946} |
| `execDaemonWindowProcesses` | {'int': 946} |
| `execDaemonWindowPssKb` | {'int': 946} |
| `exitWatchPssKb` | {'int': 946} |
| `kind` | {'str': 946} |
| `memoryTuning` | {'bool': 946} |
| `memoryWatchPssKb` | {'int': 946} |
| `picomPssKb` | {'int': 946} |
| `playwrightServerPssKb` | {'int': 946} |
| `playwrightWorkerPssKb` | {'int': 946} |
| `sandHostPssKb` | {'int': 946} |
| `sessionSyncPssKb` | {'int': 946} |
| `storeFusePssKb` | {'int': 946} |
| `supervisorPssKb` | {'int': 946} |
| `systemdJournaldPssKb` | {'int': 946} |
| `systemdOtherPssKb` | {'int': 946} |
| `trustAnchorsPssKb` | {'int': 946} |
| `uaGovernorPssKb` | {'int': 946} |
| `unrecognizedNodeProcesses` | {'int': 946} |
| `unrecognizedNodePssKb` | {'int': 946} |
| `unrecognizedOtherPssKb` | {'int': 946} |
| `webBotAuthPssKb` | {'int': 946} |
| `websockifyPssKb` | {'int': 946} |
| `windowRouterPssKb` | {'int': 946} |
| `x11vncPssKb` | {'int': 946} |
| `xfcePanelPssKb` | {'int': 946} |
| `xfwm4PssKb` | {'int': 946} |
| `xvfbPssKb` | {'int': 946} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 189} |
| `kind` | {'str': 189} |
| `source` | {'str': 189} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=946 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
