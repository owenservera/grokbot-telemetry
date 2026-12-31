# sandbox_telemetry_parse — 2026-12-31 15:23:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4844313 lines=6897
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3126 |
| `process_role_sample` | 3126 |
| `store_fuse_start` | 633 |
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
| `chromeBrowserPssKb` | {'int': 3126} |
| `chromeGpuPssKb` | {'int': 3126} |
| `chromeOtherPssKb` | {'int': 3126} |
| `chromeProcesses` | {'int': 3126} |
| `chromeProfiles` | {'int': 3126} |
| `chromeRendererMaxPssKb` | {'int': 3126} |
| `chromeRendererPssKb` | {'int': 3126} |
| `chromeRenderers` | {'int': 3126} |
| `chromeTabs` | {'int': 3126} |
| `chromeTabsProbedProfiles` | {'int': 3126} |
| `chromeUtilityPssKb` | {'int': 3126} |
| `desktopPssKb` | {'int': 3126} |
| `hostPssKb` | {'int': 3126} |
| `initMode` | {'str': 3126} |
| `kind` | {'str': 3126} |
| `memAvailableKb` | {'int': 3126} |
| `memTotalKb` | {'int': 3126} |
| `memoryTuning` | {'bool': 3126} |
| `otherPssKb` | {'int': 3126} |
| `processes` | {'int': 3126} |
| `pssFallbackProcesses` | {'int': 3126} |
| `pssShmemKb` | {'int': 3126} |
| `shmemKb` | {'int': 3126} |
| `systemdProcesses` | {'int': 3126} |
| `systemdPssKb` | {'int': 3126} |
| `tmpfsDevShmKb` | {'int': 3126} |
| `tmpfsOtherKb` | {'int': 3126} |
| `tmpfsRunKb` | {'int': 3126} |
| `tmpfsRunUserKb` | {'int': 3126} |
| `tmpfsTailnetKb` | {'int': 3126} |
| `tmpfsTotalUsedKb` | {'int': 3126} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3126} |
| `boundedLogPssKb` | {'int': 3126} |
| `boxNodeOtherPssKb` | {'int': 3126} |
| `boxSystemPssKb` | {'int': 3126} |
| `cookiePersistPssKb` | {'int': 3126} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3126} |
| `desktopOtherPssKb` | {'int': 3126} |
| `egressTunnelPssKb` | {'int': 3126} |
| `execDaemonPrimaryPssKb` | {'int': 3126} |
| `execDaemonWindowProcesses` | {'int': 3126} |
| `execDaemonWindowPssKb` | {'int': 3126} |
| `exitWatchPssKb` | {'int': 3126} |
| `kind` | {'str': 3126} |
| `memoryTuning` | {'bool': 3126} |
| `memoryWatchPssKb` | {'int': 3126} |
| `picomPssKb` | {'int': 3126} |
| `playwrightServerPssKb` | {'int': 3126} |
| `playwrightWorkerPssKb` | {'int': 3126} |
| `sandHostPssKb` | {'int': 3126} |
| `sessionSyncPssKb` | {'int': 3126} |
| `storeFusePssKb` | {'int': 3126} |
| `supervisorPssKb` | {'int': 3126} |
| `systemdJournaldPssKb` | {'int': 3126} |
| `systemdOtherPssKb` | {'int': 3126} |
| `trustAnchorsPssKb` | {'int': 3126} |
| `uaGovernorPssKb` | {'int': 3126} |
| `unrecognizedNodeProcesses` | {'int': 3126} |
| `unrecognizedNodePssKb` | {'int': 3126} |
| `unrecognizedOtherPssKb` | {'int': 3126} |
| `webBotAuthPssKb` | {'int': 3126} |
| `websockifyPssKb` | {'int': 3126} |
| `windowRouterPssKb` | {'int': 3126} |
| `x11vncPssKb` | {'int': 3126} |
| `xfcePanelPssKb` | {'int': 3126} |
| `xfwm4PssKb` | {'int': 3126} |
| `xvfbPssKb` | {'int': 3126} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 633} |
| `kind` | {'str': 633} |
| `source` | {'str': 633} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3126 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
