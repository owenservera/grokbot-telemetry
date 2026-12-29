# sandbox_telemetry_parse — 2026-12-29 02:13:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=808037 lines=1155
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 521 |
| `process_role_sample` | 521 |
| `store_fuse_start` | 105 |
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
| `chromeBrowserPssKb` | {'int': 521} |
| `chromeGpuPssKb` | {'int': 521} |
| `chromeOtherPssKb` | {'int': 521} |
| `chromeProcesses` | {'int': 521} |
| `chromeProfiles` | {'int': 521} |
| `chromeRendererMaxPssKb` | {'int': 521} |
| `chromeRendererPssKb` | {'int': 521} |
| `chromeRenderers` | {'int': 521} |
| `chromeTabs` | {'int': 521} |
| `chromeTabsProbedProfiles` | {'int': 521} |
| `chromeUtilityPssKb` | {'int': 521} |
| `desktopPssKb` | {'int': 521} |
| `hostPssKb` | {'int': 521} |
| `initMode` | {'str': 521} |
| `kind` | {'str': 521} |
| `memAvailableKb` | {'int': 521} |
| `memTotalKb` | {'int': 521} |
| `memoryTuning` | {'bool': 521} |
| `otherPssKb` | {'int': 521} |
| `processes` | {'int': 521} |
| `pssFallbackProcesses` | {'int': 521} |
| `pssShmemKb` | {'int': 521} |
| `shmemKb` | {'int': 521} |
| `systemdProcesses` | {'int': 521} |
| `systemdPssKb` | {'int': 521} |
| `tmpfsDevShmKb` | {'int': 521} |
| `tmpfsOtherKb` | {'int': 521} |
| `tmpfsRunKb` | {'int': 521} |
| `tmpfsRunUserKb` | {'int': 521} |
| `tmpfsTailnetKb` | {'int': 521} |
| `tmpfsTotalUsedKb` | {'int': 521} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 521} |
| `boundedLogPssKb` | {'int': 521} |
| `boxNodeOtherPssKb` | {'int': 521} |
| `boxSystemPssKb` | {'int': 521} |
| `cookiePersistPssKb` | {'int': 521} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 521} |
| `desktopOtherPssKb` | {'int': 521} |
| `egressTunnelPssKb` | {'int': 521} |
| `execDaemonPrimaryPssKb` | {'int': 521} |
| `execDaemonWindowProcesses` | {'int': 521} |
| `execDaemonWindowPssKb` | {'int': 521} |
| `exitWatchPssKb` | {'int': 521} |
| `kind` | {'str': 521} |
| `memoryTuning` | {'bool': 521} |
| `memoryWatchPssKb` | {'int': 521} |
| `picomPssKb` | {'int': 521} |
| `playwrightServerPssKb` | {'int': 521} |
| `playwrightWorkerPssKb` | {'int': 521} |
| `sandHostPssKb` | {'int': 521} |
| `sessionSyncPssKb` | {'int': 521} |
| `storeFusePssKb` | {'int': 521} |
| `supervisorPssKb` | {'int': 521} |
| `systemdJournaldPssKb` | {'int': 521} |
| `systemdOtherPssKb` | {'int': 521} |
| `trustAnchorsPssKb` | {'int': 521} |
| `uaGovernorPssKb` | {'int': 521} |
| `unrecognizedNodeProcesses` | {'int': 521} |
| `unrecognizedNodePssKb` | {'int': 521} |
| `unrecognizedOtherPssKb` | {'int': 521} |
| `webBotAuthPssKb` | {'int': 521} |
| `websockifyPssKb` | {'int': 521} |
| `windowRouterPssKb` | {'int': 521} |
| `x11vncPssKb` | {'int': 521} |
| `xfcePanelPssKb` | {'int': 521} |
| `xfwm4PssKb` | {'int': 521} |
| `xvfbPssKb` | {'int': 521} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 105} |
| `kind` | {'str': 105} |
| `source` | {'str': 105} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=521 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
