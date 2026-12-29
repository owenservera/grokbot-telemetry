# sandbox_telemetry_parse — 2026-12-29 04:49:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=990779 lines=1414
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 639 |
| `process_role_sample` | 639 |
| `store_fuse_start` | 128 |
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
| `chromeBrowserPssKb` | {'int': 639} |
| `chromeGpuPssKb` | {'int': 639} |
| `chromeOtherPssKb` | {'int': 639} |
| `chromeProcesses` | {'int': 639} |
| `chromeProfiles` | {'int': 639} |
| `chromeRendererMaxPssKb` | {'int': 639} |
| `chromeRendererPssKb` | {'int': 639} |
| `chromeRenderers` | {'int': 639} |
| `chromeTabs` | {'int': 639} |
| `chromeTabsProbedProfiles` | {'int': 639} |
| `chromeUtilityPssKb` | {'int': 639} |
| `desktopPssKb` | {'int': 639} |
| `hostPssKb` | {'int': 639} |
| `initMode` | {'str': 639} |
| `kind` | {'str': 639} |
| `memAvailableKb` | {'int': 639} |
| `memTotalKb` | {'int': 639} |
| `memoryTuning` | {'bool': 639} |
| `otherPssKb` | {'int': 639} |
| `processes` | {'int': 639} |
| `pssFallbackProcesses` | {'int': 639} |
| `pssShmemKb` | {'int': 639} |
| `shmemKb` | {'int': 639} |
| `systemdProcesses` | {'int': 639} |
| `systemdPssKb` | {'int': 639} |
| `tmpfsDevShmKb` | {'int': 639} |
| `tmpfsOtherKb` | {'int': 639} |
| `tmpfsRunKb` | {'int': 639} |
| `tmpfsRunUserKb` | {'int': 639} |
| `tmpfsTailnetKb` | {'int': 639} |
| `tmpfsTotalUsedKb` | {'int': 639} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 639} |
| `boundedLogPssKb` | {'int': 639} |
| `boxNodeOtherPssKb` | {'int': 639} |
| `boxSystemPssKb` | {'int': 639} |
| `cookiePersistPssKb` | {'int': 639} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 639} |
| `desktopOtherPssKb` | {'int': 639} |
| `egressTunnelPssKb` | {'int': 639} |
| `execDaemonPrimaryPssKb` | {'int': 639} |
| `execDaemonWindowProcesses` | {'int': 639} |
| `execDaemonWindowPssKb` | {'int': 639} |
| `exitWatchPssKb` | {'int': 639} |
| `kind` | {'str': 639} |
| `memoryTuning` | {'bool': 639} |
| `memoryWatchPssKb` | {'int': 639} |
| `picomPssKb` | {'int': 639} |
| `playwrightServerPssKb` | {'int': 639} |
| `playwrightWorkerPssKb` | {'int': 639} |
| `sandHostPssKb` | {'int': 639} |
| `sessionSyncPssKb` | {'int': 639} |
| `storeFusePssKb` | {'int': 639} |
| `supervisorPssKb` | {'int': 639} |
| `systemdJournaldPssKb` | {'int': 639} |
| `systemdOtherPssKb` | {'int': 639} |
| `trustAnchorsPssKb` | {'int': 639} |
| `uaGovernorPssKb` | {'int': 639} |
| `unrecognizedNodeProcesses` | {'int': 639} |
| `unrecognizedNodePssKb` | {'int': 639} |
| `unrecognizedOtherPssKb` | {'int': 639} |
| `webBotAuthPssKb` | {'int': 639} |
| `websockifyPssKb` | {'int': 639} |
| `windowRouterPssKb` | {'int': 639} |
| `x11vncPssKb` | {'int': 639} |
| `xfcePanelPssKb` | {'int': 639} |
| `xfwm4PssKb` | {'int': 639} |
| `xvfbPssKb` | {'int': 639} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 128} |
| `kind` | {'str': 128} |
| `source` | {'str': 128} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=639 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
