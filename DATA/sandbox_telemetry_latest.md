# sandbox_telemetry_parse — 2026-12-29 10:05:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1334391 lines=1899
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 861 |
| `process_role_sample` | 861 |
| `store_fuse_start` | 169 |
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
| `chromeBrowserPssKb` | {'int': 861} |
| `chromeGpuPssKb` | {'int': 861} |
| `chromeOtherPssKb` | {'int': 861} |
| `chromeProcesses` | {'int': 861} |
| `chromeProfiles` | {'int': 861} |
| `chromeRendererMaxPssKb` | {'int': 861} |
| `chromeRendererPssKb` | {'int': 861} |
| `chromeRenderers` | {'int': 861} |
| `chromeTabs` | {'int': 861} |
| `chromeTabsProbedProfiles` | {'int': 861} |
| `chromeUtilityPssKb` | {'int': 861} |
| `desktopPssKb` | {'int': 861} |
| `hostPssKb` | {'int': 861} |
| `initMode` | {'str': 861} |
| `kind` | {'str': 861} |
| `memAvailableKb` | {'int': 861} |
| `memTotalKb` | {'int': 861} |
| `memoryTuning` | {'bool': 861} |
| `otherPssKb` | {'int': 861} |
| `processes` | {'int': 861} |
| `pssFallbackProcesses` | {'int': 861} |
| `pssShmemKb` | {'int': 861} |
| `shmemKb` | {'int': 861} |
| `systemdProcesses` | {'int': 861} |
| `systemdPssKb` | {'int': 861} |
| `tmpfsDevShmKb` | {'int': 861} |
| `tmpfsOtherKb` | {'int': 861} |
| `tmpfsRunKb` | {'int': 861} |
| `tmpfsRunUserKb` | {'int': 861} |
| `tmpfsTailnetKb` | {'int': 861} |
| `tmpfsTotalUsedKb` | {'int': 861} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 861} |
| `boundedLogPssKb` | {'int': 861} |
| `boxNodeOtherPssKb` | {'int': 861} |
| `boxSystemPssKb` | {'int': 861} |
| `cookiePersistPssKb` | {'int': 861} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 861} |
| `desktopOtherPssKb` | {'int': 861} |
| `egressTunnelPssKb` | {'int': 861} |
| `execDaemonPrimaryPssKb` | {'int': 861} |
| `execDaemonWindowProcesses` | {'int': 861} |
| `execDaemonWindowPssKb` | {'int': 861} |
| `exitWatchPssKb` | {'int': 861} |
| `kind` | {'str': 861} |
| `memoryTuning` | {'bool': 861} |
| `memoryWatchPssKb` | {'int': 861} |
| `picomPssKb` | {'int': 861} |
| `playwrightServerPssKb` | {'int': 861} |
| `playwrightWorkerPssKb` | {'int': 861} |
| `sandHostPssKb` | {'int': 861} |
| `sessionSyncPssKb` | {'int': 861} |
| `storeFusePssKb` | {'int': 861} |
| `supervisorPssKb` | {'int': 861} |
| `systemdJournaldPssKb` | {'int': 861} |
| `systemdOtherPssKb` | {'int': 861} |
| `trustAnchorsPssKb` | {'int': 861} |
| `uaGovernorPssKb` | {'int': 861} |
| `unrecognizedNodeProcesses` | {'int': 861} |
| `unrecognizedNodePssKb` | {'int': 861} |
| `unrecognizedOtherPssKb` | {'int': 861} |
| `webBotAuthPssKb` | {'int': 861} |
| `websockifyPssKb` | {'int': 861} |
| `windowRouterPssKb` | {'int': 861} |
| `x11vncPssKb` | {'int': 861} |
| `xfcePanelPssKb` | {'int': 861} |
| `xfwm4PssKb` | {'int': 861} |
| `xvfbPssKb` | {'int': 861} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 169} |
| `kind` | {'str': 169} |
| `source` | {'str': 169} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=861 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
