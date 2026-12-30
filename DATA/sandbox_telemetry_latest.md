# sandbox_telemetry_parse — 2026-12-30 11:43:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3042415 lines=4318
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1964 |
| `process_role_sample` | 1964 |
| `store_fuse_start` | 382 |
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
| `chromeBrowserPssKb` | {'int': 1964} |
| `chromeGpuPssKb` | {'int': 1964} |
| `chromeOtherPssKb` | {'int': 1964} |
| `chromeProcesses` | {'int': 1964} |
| `chromeProfiles` | {'int': 1964} |
| `chromeRendererMaxPssKb` | {'int': 1964} |
| `chromeRendererPssKb` | {'int': 1964} |
| `chromeRenderers` | {'int': 1964} |
| `chromeTabs` | {'int': 1964} |
| `chromeTabsProbedProfiles` | {'int': 1964} |
| `chromeUtilityPssKb` | {'int': 1964} |
| `desktopPssKb` | {'int': 1964} |
| `hostPssKb` | {'int': 1964} |
| `initMode` | {'str': 1964} |
| `kind` | {'str': 1964} |
| `memAvailableKb` | {'int': 1964} |
| `memTotalKb` | {'int': 1964} |
| `memoryTuning` | {'bool': 1964} |
| `otherPssKb` | {'int': 1964} |
| `processes` | {'int': 1964} |
| `pssFallbackProcesses` | {'int': 1964} |
| `pssShmemKb` | {'int': 1964} |
| `shmemKb` | {'int': 1964} |
| `systemdProcesses` | {'int': 1964} |
| `systemdPssKb` | {'int': 1964} |
| `tmpfsDevShmKb` | {'int': 1964} |
| `tmpfsOtherKb` | {'int': 1964} |
| `tmpfsRunKb` | {'int': 1964} |
| `tmpfsRunUserKb` | {'int': 1964} |
| `tmpfsTailnetKb` | {'int': 1964} |
| `tmpfsTotalUsedKb` | {'int': 1964} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1964} |
| `boundedLogPssKb` | {'int': 1964} |
| `boxNodeOtherPssKb` | {'int': 1964} |
| `boxSystemPssKb` | {'int': 1964} |
| `cookiePersistPssKb` | {'int': 1964} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1964} |
| `desktopOtherPssKb` | {'int': 1964} |
| `egressTunnelPssKb` | {'int': 1964} |
| `execDaemonPrimaryPssKb` | {'int': 1964} |
| `execDaemonWindowProcesses` | {'int': 1964} |
| `execDaemonWindowPssKb` | {'int': 1964} |
| `exitWatchPssKb` | {'int': 1964} |
| `kind` | {'str': 1964} |
| `memoryTuning` | {'bool': 1964} |
| `memoryWatchPssKb` | {'int': 1964} |
| `picomPssKb` | {'int': 1964} |
| `playwrightServerPssKb` | {'int': 1964} |
| `playwrightWorkerPssKb` | {'int': 1964} |
| `sandHostPssKb` | {'int': 1964} |
| `sessionSyncPssKb` | {'int': 1964} |
| `storeFusePssKb` | {'int': 1964} |
| `supervisorPssKb` | {'int': 1964} |
| `systemdJournaldPssKb` | {'int': 1964} |
| `systemdOtherPssKb` | {'int': 1964} |
| `trustAnchorsPssKb` | {'int': 1964} |
| `uaGovernorPssKb` | {'int': 1964} |
| `unrecognizedNodeProcesses` | {'int': 1964} |
| `unrecognizedNodePssKb` | {'int': 1964} |
| `unrecognizedOtherPssKb` | {'int': 1964} |
| `webBotAuthPssKb` | {'int': 1964} |
| `websockifyPssKb` | {'int': 1964} |
| `windowRouterPssKb` | {'int': 1964} |
| `x11vncPssKb` | {'int': 1964} |
| `xfcePanelPssKb` | {'int': 1964} |
| `xfwm4PssKb` | {'int': 1964} |
| `xvfbPssKb` | {'int': 1964} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 382} |
| `kind` | {'str': 382} |
| `source` | {'str': 382} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1964 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
