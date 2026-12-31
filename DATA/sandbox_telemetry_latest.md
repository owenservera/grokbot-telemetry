# sandbox_telemetry_parse — 2026-12-31 12:56:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4681451 lines=6663
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3021 |
| `process_role_sample` | 3021 |
| `store_fuse_start` | 609 |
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
| `chromeBrowserPssKb` | {'int': 3021} |
| `chromeGpuPssKb` | {'int': 3021} |
| `chromeOtherPssKb` | {'int': 3021} |
| `chromeProcesses` | {'int': 3021} |
| `chromeProfiles` | {'int': 3021} |
| `chromeRendererMaxPssKb` | {'int': 3021} |
| `chromeRendererPssKb` | {'int': 3021} |
| `chromeRenderers` | {'int': 3021} |
| `chromeTabs` | {'int': 3021} |
| `chromeTabsProbedProfiles` | {'int': 3021} |
| `chromeUtilityPssKb` | {'int': 3021} |
| `desktopPssKb` | {'int': 3021} |
| `hostPssKb` | {'int': 3021} |
| `initMode` | {'str': 3021} |
| `kind` | {'str': 3021} |
| `memAvailableKb` | {'int': 3021} |
| `memTotalKb` | {'int': 3021} |
| `memoryTuning` | {'bool': 3021} |
| `otherPssKb` | {'int': 3021} |
| `processes` | {'int': 3021} |
| `pssFallbackProcesses` | {'int': 3021} |
| `pssShmemKb` | {'int': 3021} |
| `shmemKb` | {'int': 3021} |
| `systemdProcesses` | {'int': 3021} |
| `systemdPssKb` | {'int': 3021} |
| `tmpfsDevShmKb` | {'int': 3021} |
| `tmpfsOtherKb` | {'int': 3021} |
| `tmpfsRunKb` | {'int': 3021} |
| `tmpfsRunUserKb` | {'int': 3021} |
| `tmpfsTailnetKb` | {'int': 3021} |
| `tmpfsTotalUsedKb` | {'int': 3021} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3021} |
| `boundedLogPssKb` | {'int': 3021} |
| `boxNodeOtherPssKb` | {'int': 3021} |
| `boxSystemPssKb` | {'int': 3021} |
| `cookiePersistPssKb` | {'int': 3021} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3021} |
| `desktopOtherPssKb` | {'int': 3021} |
| `egressTunnelPssKb` | {'int': 3021} |
| `execDaemonPrimaryPssKb` | {'int': 3021} |
| `execDaemonWindowProcesses` | {'int': 3021} |
| `execDaemonWindowPssKb` | {'int': 3021} |
| `exitWatchPssKb` | {'int': 3021} |
| `kind` | {'str': 3021} |
| `memoryTuning` | {'bool': 3021} |
| `memoryWatchPssKb` | {'int': 3021} |
| `picomPssKb` | {'int': 3021} |
| `playwrightServerPssKb` | {'int': 3021} |
| `playwrightWorkerPssKb` | {'int': 3021} |
| `sandHostPssKb` | {'int': 3021} |
| `sessionSyncPssKb` | {'int': 3021} |
| `storeFusePssKb` | {'int': 3021} |
| `supervisorPssKb` | {'int': 3021} |
| `systemdJournaldPssKb` | {'int': 3021} |
| `systemdOtherPssKb` | {'int': 3021} |
| `trustAnchorsPssKb` | {'int': 3021} |
| `uaGovernorPssKb` | {'int': 3021} |
| `unrecognizedNodeProcesses` | {'int': 3021} |
| `unrecognizedNodePssKb` | {'int': 3021} |
| `unrecognizedOtherPssKb` | {'int': 3021} |
| `webBotAuthPssKb` | {'int': 3021} |
| `websockifyPssKb` | {'int': 3021} |
| `windowRouterPssKb` | {'int': 3021} |
| `x11vncPssKb` | {'int': 3021} |
| `xfcePanelPssKb` | {'int': 3021} |
| `xfwm4PssKb` | {'int': 3021} |
| `xvfbPssKb` | {'int': 3021} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 609} |
| `kind` | {'str': 609} |
| `source` | {'str': 609} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3021 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
