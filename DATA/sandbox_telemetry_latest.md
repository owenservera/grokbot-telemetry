# sandbox_telemetry_parse — 2026-12-31 04:24:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4122068 lines=5868
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2660 |
| `process_role_sample` | 2660 |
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
| `chromeBrowserPssKb` | {'int': 2660} |
| `chromeGpuPssKb` | {'int': 2660} |
| `chromeOtherPssKb` | {'int': 2660} |
| `chromeProcesses` | {'int': 2660} |
| `chromeProfiles` | {'int': 2660} |
| `chromeRendererMaxPssKb` | {'int': 2660} |
| `chromeRendererPssKb` | {'int': 2660} |
| `chromeRenderers` | {'int': 2660} |
| `chromeTabs` | {'int': 2660} |
| `chromeTabsProbedProfiles` | {'int': 2660} |
| `chromeUtilityPssKb` | {'int': 2660} |
| `desktopPssKb` | {'int': 2660} |
| `hostPssKb` | {'int': 2660} |
| `initMode` | {'str': 2660} |
| `kind` | {'str': 2660} |
| `memAvailableKb` | {'int': 2660} |
| `memTotalKb` | {'int': 2660} |
| `memoryTuning` | {'bool': 2660} |
| `otherPssKb` | {'int': 2660} |
| `processes` | {'int': 2660} |
| `pssFallbackProcesses` | {'int': 2660} |
| `pssShmemKb` | {'int': 2660} |
| `shmemKb` | {'int': 2660} |
| `systemdProcesses` | {'int': 2660} |
| `systemdPssKb` | {'int': 2660} |
| `tmpfsDevShmKb` | {'int': 2660} |
| `tmpfsOtherKb` | {'int': 2660} |
| `tmpfsRunKb` | {'int': 2660} |
| `tmpfsRunUserKb` | {'int': 2660} |
| `tmpfsTailnetKb` | {'int': 2660} |
| `tmpfsTotalUsedKb` | {'int': 2660} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2660} |
| `boundedLogPssKb` | {'int': 2660} |
| `boxNodeOtherPssKb` | {'int': 2660} |
| `boxSystemPssKb` | {'int': 2660} |
| `cookiePersistPssKb` | {'int': 2660} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2660} |
| `desktopOtherPssKb` | {'int': 2660} |
| `egressTunnelPssKb` | {'int': 2660} |
| `execDaemonPrimaryPssKb` | {'int': 2660} |
| `execDaemonWindowProcesses` | {'int': 2660} |
| `execDaemonWindowPssKb` | {'int': 2660} |
| `exitWatchPssKb` | {'int': 2660} |
| `kind` | {'str': 2660} |
| `memoryTuning` | {'bool': 2660} |
| `memoryWatchPssKb` | {'int': 2660} |
| `picomPssKb` | {'int': 2660} |
| `playwrightServerPssKb` | {'int': 2660} |
| `playwrightWorkerPssKb` | {'int': 2660} |
| `sandHostPssKb` | {'int': 2660} |
| `sessionSyncPssKb` | {'int': 2660} |
| `storeFusePssKb` | {'int': 2660} |
| `supervisorPssKb` | {'int': 2660} |
| `systemdJournaldPssKb` | {'int': 2660} |
| `systemdOtherPssKb` | {'int': 2660} |
| `trustAnchorsPssKb` | {'int': 2660} |
| `uaGovernorPssKb` | {'int': 2660} |
| `unrecognizedNodeProcesses` | {'int': 2660} |
| `unrecognizedNodePssKb` | {'int': 2660} |
| `unrecognizedOtherPssKb` | {'int': 2660} |
| `webBotAuthPssKb` | {'int': 2660} |
| `websockifyPssKb` | {'int': 2660} |
| `windowRouterPssKb` | {'int': 2660} |
| `x11vncPssKb` | {'int': 2660} |
| `xfcePanelPssKb` | {'int': 2660} |
| `xfwm4PssKb` | {'int': 2660} |
| `xvfbPssKb` | {'int': 2660} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 536} |
| `kind` | {'str': 536} |
| `source` | {'str': 536} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2660 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
