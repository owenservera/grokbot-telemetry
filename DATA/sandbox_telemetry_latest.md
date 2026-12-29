# sandbox_telemetry_parse — 2026-12-29 12:37:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1498815 lines=2136
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 967 |
| `process_role_sample` | 967 |
| `store_fuse_start` | 194 |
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
| `chromeBrowserPssKb` | {'int': 967} |
| `chromeGpuPssKb` | {'int': 967} |
| `chromeOtherPssKb` | {'int': 967} |
| `chromeProcesses` | {'int': 967} |
| `chromeProfiles` | {'int': 967} |
| `chromeRendererMaxPssKb` | {'int': 967} |
| `chromeRendererPssKb` | {'int': 967} |
| `chromeRenderers` | {'int': 967} |
| `chromeTabs` | {'int': 967} |
| `chromeTabsProbedProfiles` | {'int': 967} |
| `chromeUtilityPssKb` | {'int': 967} |
| `desktopPssKb` | {'int': 967} |
| `hostPssKb` | {'int': 967} |
| `initMode` | {'str': 967} |
| `kind` | {'str': 967} |
| `memAvailableKb` | {'int': 967} |
| `memTotalKb` | {'int': 967} |
| `memoryTuning` | {'bool': 967} |
| `otherPssKb` | {'int': 967} |
| `processes` | {'int': 967} |
| `pssFallbackProcesses` | {'int': 967} |
| `pssShmemKb` | {'int': 967} |
| `shmemKb` | {'int': 967} |
| `systemdProcesses` | {'int': 967} |
| `systemdPssKb` | {'int': 967} |
| `tmpfsDevShmKb` | {'int': 967} |
| `tmpfsOtherKb` | {'int': 967} |
| `tmpfsRunKb` | {'int': 967} |
| `tmpfsRunUserKb` | {'int': 967} |
| `tmpfsTailnetKb` | {'int': 967} |
| `tmpfsTotalUsedKb` | {'int': 967} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 967} |
| `boundedLogPssKb` | {'int': 967} |
| `boxNodeOtherPssKb` | {'int': 967} |
| `boxSystemPssKb` | {'int': 967} |
| `cookiePersistPssKb` | {'int': 967} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 967} |
| `desktopOtherPssKb` | {'int': 967} |
| `egressTunnelPssKb` | {'int': 967} |
| `execDaemonPrimaryPssKb` | {'int': 967} |
| `execDaemonWindowProcesses` | {'int': 967} |
| `execDaemonWindowPssKb` | {'int': 967} |
| `exitWatchPssKb` | {'int': 967} |
| `kind` | {'str': 967} |
| `memoryTuning` | {'bool': 967} |
| `memoryWatchPssKb` | {'int': 967} |
| `picomPssKb` | {'int': 967} |
| `playwrightServerPssKb` | {'int': 967} |
| `playwrightWorkerPssKb` | {'int': 967} |
| `sandHostPssKb` | {'int': 967} |
| `sessionSyncPssKb` | {'int': 967} |
| `storeFusePssKb` | {'int': 967} |
| `supervisorPssKb` | {'int': 967} |
| `systemdJournaldPssKb` | {'int': 967} |
| `systemdOtherPssKb` | {'int': 967} |
| `trustAnchorsPssKb` | {'int': 967} |
| `uaGovernorPssKb` | {'int': 967} |
| `unrecognizedNodeProcesses` | {'int': 967} |
| `unrecognizedNodePssKb` | {'int': 967} |
| `unrecognizedOtherPssKb` | {'int': 967} |
| `webBotAuthPssKb` | {'int': 967} |
| `websockifyPssKb` | {'int': 967} |
| `windowRouterPssKb` | {'int': 967} |
| `x11vncPssKb` | {'int': 967} |
| `xfcePanelPssKb` | {'int': 967} |
| `xfwm4PssKb` | {'int': 967} |
| `xvfbPssKb` | {'int': 967} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 194} |
| `kind` | {'str': 194} |
| `source` | {'str': 194} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=967 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
