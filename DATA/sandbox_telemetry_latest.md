# sandbox_telemetry_parse — 2026-12-29 03:47:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=909093 lines=1303
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 586 |
| `process_role_sample` | 586 |
| `store_fuse_start` | 123 |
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
| `chromeBrowserPssKb` | {'int': 586} |
| `chromeGpuPssKb` | {'int': 586} |
| `chromeOtherPssKb` | {'int': 586} |
| `chromeProcesses` | {'int': 586} |
| `chromeProfiles` | {'int': 586} |
| `chromeRendererMaxPssKb` | {'int': 586} |
| `chromeRendererPssKb` | {'int': 586} |
| `chromeRenderers` | {'int': 586} |
| `chromeTabs` | {'int': 586} |
| `chromeTabsProbedProfiles` | {'int': 586} |
| `chromeUtilityPssKb` | {'int': 586} |
| `desktopPssKb` | {'int': 586} |
| `hostPssKb` | {'int': 586} |
| `initMode` | {'str': 586} |
| `kind` | {'str': 586} |
| `memAvailableKb` | {'int': 586} |
| `memTotalKb` | {'int': 586} |
| `memoryTuning` | {'bool': 586} |
| `otherPssKb` | {'int': 586} |
| `processes` | {'int': 586} |
| `pssFallbackProcesses` | {'int': 586} |
| `pssShmemKb` | {'int': 586} |
| `shmemKb` | {'int': 586} |
| `systemdProcesses` | {'int': 586} |
| `systemdPssKb` | {'int': 586} |
| `tmpfsDevShmKb` | {'int': 586} |
| `tmpfsOtherKb` | {'int': 586} |
| `tmpfsRunKb` | {'int': 586} |
| `tmpfsRunUserKb` | {'int': 586} |
| `tmpfsTailnetKb` | {'int': 586} |
| `tmpfsTotalUsedKb` | {'int': 586} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 586} |
| `boundedLogPssKb` | {'int': 586} |
| `boxNodeOtherPssKb` | {'int': 586} |
| `boxSystemPssKb` | {'int': 586} |
| `cookiePersistPssKb` | {'int': 586} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 586} |
| `desktopOtherPssKb` | {'int': 586} |
| `egressTunnelPssKb` | {'int': 586} |
| `execDaemonPrimaryPssKb` | {'int': 586} |
| `execDaemonWindowProcesses` | {'int': 586} |
| `execDaemonWindowPssKb` | {'int': 586} |
| `exitWatchPssKb` | {'int': 586} |
| `kind` | {'str': 586} |
| `memoryTuning` | {'bool': 586} |
| `memoryWatchPssKb` | {'int': 586} |
| `picomPssKb` | {'int': 586} |
| `playwrightServerPssKb` | {'int': 586} |
| `playwrightWorkerPssKb` | {'int': 586} |
| `sandHostPssKb` | {'int': 586} |
| `sessionSyncPssKb` | {'int': 586} |
| `storeFusePssKb` | {'int': 586} |
| `supervisorPssKb` | {'int': 586} |
| `systemdJournaldPssKb` | {'int': 586} |
| `systemdOtherPssKb` | {'int': 586} |
| `trustAnchorsPssKb` | {'int': 586} |
| `uaGovernorPssKb` | {'int': 586} |
| `unrecognizedNodeProcesses` | {'int': 586} |
| `unrecognizedNodePssKb` | {'int': 586} |
| `unrecognizedOtherPssKb` | {'int': 586} |
| `webBotAuthPssKb` | {'int': 586} |
| `websockifyPssKb` | {'int': 586} |
| `windowRouterPssKb` | {'int': 586} |
| `x11vncPssKb` | {'int': 586} |
| `xfcePanelPssKb` | {'int': 586} |
| `xfwm4PssKb` | {'int': 586} |
| `xvfbPssKb` | {'int': 586} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 123} |
| `kind` | {'str': 123} |
| `source` | {'str': 123} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=586 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
