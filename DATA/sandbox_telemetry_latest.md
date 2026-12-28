# sandbox_telemetry_parse — 2026-12-28 21:46:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=495191 lines=715
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 319 |
| `process_role_sample` | 319 |
| `store_fuse_start` | 69 |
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
| `chromeBrowserPssKb` | {'int': 319} |
| `chromeGpuPssKb` | {'int': 319} |
| `chromeOtherPssKb` | {'int': 319} |
| `chromeProcesses` | {'int': 319} |
| `chromeProfiles` | {'int': 319} |
| `chromeRendererMaxPssKb` | {'int': 319} |
| `chromeRendererPssKb` | {'int': 319} |
| `chromeRenderers` | {'int': 319} |
| `chromeTabs` | {'int': 319} |
| `chromeTabsProbedProfiles` | {'int': 319} |
| `chromeUtilityPssKb` | {'int': 319} |
| `desktopPssKb` | {'int': 319} |
| `hostPssKb` | {'int': 319} |
| `initMode` | {'str': 319} |
| `kind` | {'str': 319} |
| `memAvailableKb` | {'int': 319} |
| `memTotalKb` | {'int': 319} |
| `memoryTuning` | {'bool': 319} |
| `otherPssKb` | {'int': 319} |
| `processes` | {'int': 319} |
| `pssFallbackProcesses` | {'int': 319} |
| `pssShmemKb` | {'int': 319} |
| `shmemKb` | {'int': 319} |
| `systemdProcesses` | {'int': 319} |
| `systemdPssKb` | {'int': 319} |
| `tmpfsDevShmKb` | {'int': 319} |
| `tmpfsOtherKb` | {'int': 319} |
| `tmpfsRunKb` | {'int': 319} |
| `tmpfsRunUserKb` | {'int': 319} |
| `tmpfsTailnetKb` | {'int': 319} |
| `tmpfsTotalUsedKb` | {'int': 319} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 319} |
| `boundedLogPssKb` | {'int': 319} |
| `boxNodeOtherPssKb` | {'int': 319} |
| `boxSystemPssKb` | {'int': 319} |
| `cookiePersistPssKb` | {'int': 319} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 319} |
| `desktopOtherPssKb` | {'int': 319} |
| `egressTunnelPssKb` | {'int': 319} |
| `execDaemonPrimaryPssKb` | {'int': 319} |
| `execDaemonWindowProcesses` | {'int': 319} |
| `execDaemonWindowPssKb` | {'int': 319} |
| `exitWatchPssKb` | {'int': 319} |
| `kind` | {'str': 319} |
| `memoryTuning` | {'bool': 319} |
| `memoryWatchPssKb` | {'int': 319} |
| `picomPssKb` | {'int': 319} |
| `playwrightServerPssKb` | {'int': 319} |
| `playwrightWorkerPssKb` | {'int': 319} |
| `sandHostPssKb` | {'int': 319} |
| `sessionSyncPssKb` | {'int': 319} |
| `storeFusePssKb` | {'int': 319} |
| `supervisorPssKb` | {'int': 319} |
| `systemdJournaldPssKb` | {'int': 319} |
| `systemdOtherPssKb` | {'int': 319} |
| `trustAnchorsPssKb` | {'int': 319} |
| `uaGovernorPssKb` | {'int': 319} |
| `unrecognizedNodeProcesses` | {'int': 319} |
| `unrecognizedNodePssKb` | {'int': 319} |
| `unrecognizedOtherPssKb` | {'int': 319} |
| `webBotAuthPssKb` | {'int': 319} |
| `websockifyPssKb` | {'int': 319} |
| `windowRouterPssKb` | {'int': 319} |
| `x11vncPssKb` | {'int': 319} |
| `xfcePanelPssKb` | {'int': 319} |
| `xfwm4PssKb` | {'int': 319} |
| `xvfbPssKb` | {'int': 319} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 69} |
| `kind` | {'str': 69} |
| `source` | {'str': 69} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=319 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
