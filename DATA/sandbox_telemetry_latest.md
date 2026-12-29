# sandbox_telemetry_parse — 2026-12-29 07:58:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1192293 lines=1702
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 769 |
| `process_role_sample` | 769 |
| `store_fuse_start` | 156 |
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
| `chromeBrowserPssKb` | {'int': 769} |
| `chromeGpuPssKb` | {'int': 769} |
| `chromeOtherPssKb` | {'int': 769} |
| `chromeProcesses` | {'int': 769} |
| `chromeProfiles` | {'int': 769} |
| `chromeRendererMaxPssKb` | {'int': 769} |
| `chromeRendererPssKb` | {'int': 769} |
| `chromeRenderers` | {'int': 769} |
| `chromeTabs` | {'int': 769} |
| `chromeTabsProbedProfiles` | {'int': 769} |
| `chromeUtilityPssKb` | {'int': 769} |
| `desktopPssKb` | {'int': 769} |
| `hostPssKb` | {'int': 769} |
| `initMode` | {'str': 769} |
| `kind` | {'str': 769} |
| `memAvailableKb` | {'int': 769} |
| `memTotalKb` | {'int': 769} |
| `memoryTuning` | {'bool': 769} |
| `otherPssKb` | {'int': 769} |
| `processes` | {'int': 769} |
| `pssFallbackProcesses` | {'int': 769} |
| `pssShmemKb` | {'int': 769} |
| `shmemKb` | {'int': 769} |
| `systemdProcesses` | {'int': 769} |
| `systemdPssKb` | {'int': 769} |
| `tmpfsDevShmKb` | {'int': 769} |
| `tmpfsOtherKb` | {'int': 769} |
| `tmpfsRunKb` | {'int': 769} |
| `tmpfsRunUserKb` | {'int': 769} |
| `tmpfsTailnetKb` | {'int': 769} |
| `tmpfsTotalUsedKb` | {'int': 769} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 769} |
| `boundedLogPssKb` | {'int': 769} |
| `boxNodeOtherPssKb` | {'int': 769} |
| `boxSystemPssKb` | {'int': 769} |
| `cookiePersistPssKb` | {'int': 769} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 769} |
| `desktopOtherPssKb` | {'int': 769} |
| `egressTunnelPssKb` | {'int': 769} |
| `execDaemonPrimaryPssKb` | {'int': 769} |
| `execDaemonWindowProcesses` | {'int': 769} |
| `execDaemonWindowPssKb` | {'int': 769} |
| `exitWatchPssKb` | {'int': 769} |
| `kind` | {'str': 769} |
| `memoryTuning` | {'bool': 769} |
| `memoryWatchPssKb` | {'int': 769} |
| `picomPssKb` | {'int': 769} |
| `playwrightServerPssKb` | {'int': 769} |
| `playwrightWorkerPssKb` | {'int': 769} |
| `sandHostPssKb` | {'int': 769} |
| `sessionSyncPssKb` | {'int': 769} |
| `storeFusePssKb` | {'int': 769} |
| `supervisorPssKb` | {'int': 769} |
| `systemdJournaldPssKb` | {'int': 769} |
| `systemdOtherPssKb` | {'int': 769} |
| `trustAnchorsPssKb` | {'int': 769} |
| `uaGovernorPssKb` | {'int': 769} |
| `unrecognizedNodeProcesses` | {'int': 769} |
| `unrecognizedNodePssKb` | {'int': 769} |
| `unrecognizedOtherPssKb` | {'int': 769} |
| `webBotAuthPssKb` | {'int': 769} |
| `websockifyPssKb` | {'int': 769} |
| `windowRouterPssKb` | {'int': 769} |
| `x11vncPssKb` | {'int': 769} |
| `xfcePanelPssKb` | {'int': 769} |
| `xfwm4PssKb` | {'int': 769} |
| `xvfbPssKb` | {'int': 769} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 156} |
| `kind` | {'str': 156} |
| `source` | {'str': 156} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=769 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
