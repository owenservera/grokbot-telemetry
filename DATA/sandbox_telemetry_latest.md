# sandbox_telemetry_parse — 2026-12-29 01:32:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=770715 lines=1101
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 497 |
| `process_role_sample` | 497 |
| `store_fuse_start` | 99 |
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
| `chromeBrowserPssKb` | {'int': 497} |
| `chromeGpuPssKb` | {'int': 497} |
| `chromeOtherPssKb` | {'int': 497} |
| `chromeProcesses` | {'int': 497} |
| `chromeProfiles` | {'int': 497} |
| `chromeRendererMaxPssKb` | {'int': 497} |
| `chromeRendererPssKb` | {'int': 497} |
| `chromeRenderers` | {'int': 497} |
| `chromeTabs` | {'int': 497} |
| `chromeTabsProbedProfiles` | {'int': 497} |
| `chromeUtilityPssKb` | {'int': 497} |
| `desktopPssKb` | {'int': 497} |
| `hostPssKb` | {'int': 497} |
| `initMode` | {'str': 497} |
| `kind` | {'str': 497} |
| `memAvailableKb` | {'int': 497} |
| `memTotalKb` | {'int': 497} |
| `memoryTuning` | {'bool': 497} |
| `otherPssKb` | {'int': 497} |
| `processes` | {'int': 497} |
| `pssFallbackProcesses` | {'int': 497} |
| `pssShmemKb` | {'int': 497} |
| `shmemKb` | {'int': 497} |
| `systemdProcesses` | {'int': 497} |
| `systemdPssKb` | {'int': 497} |
| `tmpfsDevShmKb` | {'int': 497} |
| `tmpfsOtherKb` | {'int': 497} |
| `tmpfsRunKb` | {'int': 497} |
| `tmpfsRunUserKb` | {'int': 497} |
| `tmpfsTailnetKb` | {'int': 497} |
| `tmpfsTotalUsedKb` | {'int': 497} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 497} |
| `boundedLogPssKb` | {'int': 497} |
| `boxNodeOtherPssKb` | {'int': 497} |
| `boxSystemPssKb` | {'int': 497} |
| `cookiePersistPssKb` | {'int': 497} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 497} |
| `desktopOtherPssKb` | {'int': 497} |
| `egressTunnelPssKb` | {'int': 497} |
| `execDaemonPrimaryPssKb` | {'int': 497} |
| `execDaemonWindowProcesses` | {'int': 497} |
| `execDaemonWindowPssKb` | {'int': 497} |
| `exitWatchPssKb` | {'int': 497} |
| `kind` | {'str': 497} |
| `memoryTuning` | {'bool': 497} |
| `memoryWatchPssKb` | {'int': 497} |
| `picomPssKb` | {'int': 497} |
| `playwrightServerPssKb` | {'int': 497} |
| `playwrightWorkerPssKb` | {'int': 497} |
| `sandHostPssKb` | {'int': 497} |
| `sessionSyncPssKb` | {'int': 497} |
| `storeFusePssKb` | {'int': 497} |
| `supervisorPssKb` | {'int': 497} |
| `systemdJournaldPssKb` | {'int': 497} |
| `systemdOtherPssKb` | {'int': 497} |
| `trustAnchorsPssKb` | {'int': 497} |
| `uaGovernorPssKb` | {'int': 497} |
| `unrecognizedNodeProcesses` | {'int': 497} |
| `unrecognizedNodePssKb` | {'int': 497} |
| `unrecognizedOtherPssKb` | {'int': 497} |
| `webBotAuthPssKb` | {'int': 497} |
| `websockifyPssKb` | {'int': 497} |
| `windowRouterPssKb` | {'int': 497} |
| `x11vncPssKb` | {'int': 497} |
| `xfcePanelPssKb` | {'int': 497} |
| `xfwm4PssKb` | {'int': 497} |
| `xvfbPssKb` | {'int': 497} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 99} |
| `kind` | {'str': 99} |
| `source` | {'str': 99} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=497 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
