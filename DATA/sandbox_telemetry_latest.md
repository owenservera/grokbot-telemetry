# sandbox_telemetry_parse — 2026-12-31 04:34:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4137418 lines=5888
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2670 |
| `process_role_sample` | 2670 |
| `store_fuse_start` | 536 |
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
| `chromeBrowserPssKb` | {'int': 2670} |
| `chromeGpuPssKb` | {'int': 2670} |
| `chromeOtherPssKb` | {'int': 2670} |
| `chromeProcesses` | {'int': 2670} |
| `chromeProfiles` | {'int': 2670} |
| `chromeRendererMaxPssKb` | {'int': 2670} |
| `chromeRendererPssKb` | {'int': 2670} |
| `chromeRenderers` | {'int': 2670} |
| `chromeTabs` | {'int': 2670} |
| `chromeTabsProbedProfiles` | {'int': 2670} |
| `chromeUtilityPssKb` | {'int': 2670} |
| `desktopPssKb` | {'int': 2670} |
| `hostPssKb` | {'int': 2670} |
| `initMode` | {'str': 2670} |
| `kind` | {'str': 2670} |
| `memAvailableKb` | {'int': 2670} |
| `memTotalKb` | {'int': 2670} |
| `memoryTuning` | {'bool': 2670} |
| `otherPssKb` | {'int': 2670} |
| `processes` | {'int': 2670} |
| `pssFallbackProcesses` | {'int': 2670} |
| `pssShmemKb` | {'int': 2670} |
| `shmemKb` | {'int': 2670} |
| `systemdProcesses` | {'int': 2670} |
| `systemdPssKb` | {'int': 2670} |
| `tmpfsDevShmKb` | {'int': 2670} |
| `tmpfsOtherKb` | {'int': 2670} |
| `tmpfsRunKb` | {'int': 2670} |
| `tmpfsRunUserKb` | {'int': 2670} |
| `tmpfsTailnetKb` | {'int': 2670} |
| `tmpfsTotalUsedKb` | {'int': 2670} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2670} |
| `boundedLogPssKb` | {'int': 2670} |
| `boxNodeOtherPssKb` | {'int': 2670} |
| `boxSystemPssKb` | {'int': 2670} |
| `cookiePersistPssKb` | {'int': 2670} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2670} |
| `desktopOtherPssKb` | {'int': 2670} |
| `egressTunnelPssKb` | {'int': 2670} |
| `execDaemonPrimaryPssKb` | {'int': 2670} |
| `execDaemonWindowProcesses` | {'int': 2670} |
| `execDaemonWindowPssKb` | {'int': 2670} |
| `exitWatchPssKb` | {'int': 2670} |
| `kind` | {'str': 2670} |
| `memoryTuning` | {'bool': 2670} |
| `memoryWatchPssKb` | {'int': 2670} |
| `picomPssKb` | {'int': 2670} |
| `playwrightServerPssKb` | {'int': 2670} |
| `playwrightWorkerPssKb` | {'int': 2670} |
| `sandHostPssKb` | {'int': 2670} |
| `sessionSyncPssKb` | {'int': 2670} |
| `storeFusePssKb` | {'int': 2670} |
| `supervisorPssKb` | {'int': 2670} |
| `systemdJournaldPssKb` | {'int': 2670} |
| `systemdOtherPssKb` | {'int': 2670} |
| `trustAnchorsPssKb` | {'int': 2670} |
| `uaGovernorPssKb` | {'int': 2670} |
| `unrecognizedNodeProcesses` | {'int': 2670} |
| `unrecognizedNodePssKb` | {'int': 2670} |
| `unrecognizedOtherPssKb` | {'int': 2670} |
| `webBotAuthPssKb` | {'int': 2670} |
| `websockifyPssKb` | {'int': 2670} |
| `windowRouterPssKb` | {'int': 2670} |
| `x11vncPssKb` | {'int': 2670} |
| `xfcePanelPssKb` | {'int': 2670} |
| `xfwm4PssKb` | {'int': 2670} |
| `xvfbPssKb` | {'int': 2670} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 536} |
| `kind` | {'str': 536} |
| `source` | {'str': 536} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2670 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
