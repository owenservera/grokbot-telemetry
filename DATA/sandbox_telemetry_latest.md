# sandbox_telemetry_parse — 2026-12-29 17:34:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1827015 lines=2602
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1179 |
| `process_role_sample` | 1179 |
| `store_fuse_start` | 236 |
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
| `chromeBrowserPssKb` | {'int': 1179} |
| `chromeGpuPssKb` | {'int': 1179} |
| `chromeOtherPssKb` | {'int': 1179} |
| `chromeProcesses` | {'int': 1179} |
| `chromeProfiles` | {'int': 1179} |
| `chromeRendererMaxPssKb` | {'int': 1179} |
| `chromeRendererPssKb` | {'int': 1179} |
| `chromeRenderers` | {'int': 1179} |
| `chromeTabs` | {'int': 1179} |
| `chromeTabsProbedProfiles` | {'int': 1179} |
| `chromeUtilityPssKb` | {'int': 1179} |
| `desktopPssKb` | {'int': 1179} |
| `hostPssKb` | {'int': 1179} |
| `initMode` | {'str': 1179} |
| `kind` | {'str': 1179} |
| `memAvailableKb` | {'int': 1179} |
| `memTotalKb` | {'int': 1179} |
| `memoryTuning` | {'bool': 1179} |
| `otherPssKb` | {'int': 1179} |
| `processes` | {'int': 1179} |
| `pssFallbackProcesses` | {'int': 1179} |
| `pssShmemKb` | {'int': 1179} |
| `shmemKb` | {'int': 1179} |
| `systemdProcesses` | {'int': 1179} |
| `systemdPssKb` | {'int': 1179} |
| `tmpfsDevShmKb` | {'int': 1179} |
| `tmpfsOtherKb` | {'int': 1179} |
| `tmpfsRunKb` | {'int': 1179} |
| `tmpfsRunUserKb` | {'int': 1179} |
| `tmpfsTailnetKb` | {'int': 1179} |
| `tmpfsTotalUsedKb` | {'int': 1179} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1179} |
| `boundedLogPssKb` | {'int': 1179} |
| `boxNodeOtherPssKb` | {'int': 1179} |
| `boxSystemPssKb` | {'int': 1179} |
| `cookiePersistPssKb` | {'int': 1179} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1179} |
| `desktopOtherPssKb` | {'int': 1179} |
| `egressTunnelPssKb` | {'int': 1179} |
| `execDaemonPrimaryPssKb` | {'int': 1179} |
| `execDaemonWindowProcesses` | {'int': 1179} |
| `execDaemonWindowPssKb` | {'int': 1179} |
| `exitWatchPssKb` | {'int': 1179} |
| `kind` | {'str': 1179} |
| `memoryTuning` | {'bool': 1179} |
| `memoryWatchPssKb` | {'int': 1179} |
| `picomPssKb` | {'int': 1179} |
| `playwrightServerPssKb` | {'int': 1179} |
| `playwrightWorkerPssKb` | {'int': 1179} |
| `sandHostPssKb` | {'int': 1179} |
| `sessionSyncPssKb` | {'int': 1179} |
| `storeFusePssKb` | {'int': 1179} |
| `supervisorPssKb` | {'int': 1179} |
| `systemdJournaldPssKb` | {'int': 1179} |
| `systemdOtherPssKb` | {'int': 1179} |
| `trustAnchorsPssKb` | {'int': 1179} |
| `uaGovernorPssKb` | {'int': 1179} |
| `unrecognizedNodeProcesses` | {'int': 1179} |
| `unrecognizedNodePssKb` | {'int': 1179} |
| `unrecognizedOtherPssKb` | {'int': 1179} |
| `webBotAuthPssKb` | {'int': 1179} |
| `websockifyPssKb` | {'int': 1179} |
| `windowRouterPssKb` | {'int': 1179} |
| `x11vncPssKb` | {'int': 1179} |
| `xfcePanelPssKb` | {'int': 1179} |
| `xfwm4PssKb` | {'int': 1179} |
| `xvfbPssKb` | {'int': 1179} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 236} |
| `kind` | {'str': 236} |
| `source` | {'str': 236} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1179 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
