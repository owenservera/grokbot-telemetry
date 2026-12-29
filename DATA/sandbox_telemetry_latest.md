# sandbox_telemetry_parse — 2026-12-29 06:40:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1111767 lines=1588
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 717 |
| `process_role_sample` | 717 |
| `store_fuse_start` | 146 |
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
| `chromeBrowserPssKb` | {'int': 717} |
| `chromeGpuPssKb` | {'int': 717} |
| `chromeOtherPssKb` | {'int': 717} |
| `chromeProcesses` | {'int': 717} |
| `chromeProfiles` | {'int': 717} |
| `chromeRendererMaxPssKb` | {'int': 717} |
| `chromeRendererPssKb` | {'int': 717} |
| `chromeRenderers` | {'int': 717} |
| `chromeTabs` | {'int': 717} |
| `chromeTabsProbedProfiles` | {'int': 717} |
| `chromeUtilityPssKb` | {'int': 717} |
| `desktopPssKb` | {'int': 717} |
| `hostPssKb` | {'int': 717} |
| `initMode` | {'str': 717} |
| `kind` | {'str': 717} |
| `memAvailableKb` | {'int': 717} |
| `memTotalKb` | {'int': 717} |
| `memoryTuning` | {'bool': 717} |
| `otherPssKb` | {'int': 717} |
| `processes` | {'int': 717} |
| `pssFallbackProcesses` | {'int': 717} |
| `pssShmemKb` | {'int': 717} |
| `shmemKb` | {'int': 717} |
| `systemdProcesses` | {'int': 717} |
| `systemdPssKb` | {'int': 717} |
| `tmpfsDevShmKb` | {'int': 717} |
| `tmpfsOtherKb` | {'int': 717} |
| `tmpfsRunKb` | {'int': 717} |
| `tmpfsRunUserKb` | {'int': 717} |
| `tmpfsTailnetKb` | {'int': 717} |
| `tmpfsTotalUsedKb` | {'int': 717} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 717} |
| `boundedLogPssKb` | {'int': 717} |
| `boxNodeOtherPssKb` | {'int': 717} |
| `boxSystemPssKb` | {'int': 717} |
| `cookiePersistPssKb` | {'int': 717} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 717} |
| `desktopOtherPssKb` | {'int': 717} |
| `egressTunnelPssKb` | {'int': 717} |
| `execDaemonPrimaryPssKb` | {'int': 717} |
| `execDaemonWindowProcesses` | {'int': 717} |
| `execDaemonWindowPssKb` | {'int': 717} |
| `exitWatchPssKb` | {'int': 717} |
| `kind` | {'str': 717} |
| `memoryTuning` | {'bool': 717} |
| `memoryWatchPssKb` | {'int': 717} |
| `picomPssKb` | {'int': 717} |
| `playwrightServerPssKb` | {'int': 717} |
| `playwrightWorkerPssKb` | {'int': 717} |
| `sandHostPssKb` | {'int': 717} |
| `sessionSyncPssKb` | {'int': 717} |
| `storeFusePssKb` | {'int': 717} |
| `supervisorPssKb` | {'int': 717} |
| `systemdJournaldPssKb` | {'int': 717} |
| `systemdOtherPssKb` | {'int': 717} |
| `trustAnchorsPssKb` | {'int': 717} |
| `uaGovernorPssKb` | {'int': 717} |
| `unrecognizedNodeProcesses` | {'int': 717} |
| `unrecognizedNodePssKb` | {'int': 717} |
| `unrecognizedOtherPssKb` | {'int': 717} |
| `webBotAuthPssKb` | {'int': 717} |
| `websockifyPssKb` | {'int': 717} |
| `windowRouterPssKb` | {'int': 717} |
| `x11vncPssKb` | {'int': 717} |
| `xfcePanelPssKb` | {'int': 717} |
| `xfwm4PssKb` | {'int': 717} |
| `xvfbPssKb` | {'int': 717} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 146} |
| `kind` | {'str': 146} |
| `source` | {'str': 146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=717 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
