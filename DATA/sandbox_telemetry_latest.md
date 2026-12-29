# sandbox_telemetry_parse — 2026-12-29 02:15:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=811102 lines=1159
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 523 |
| `process_role_sample` | 523 |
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
| `chromeBrowserPssKb` | {'int': 523} |
| `chromeGpuPssKb` | {'int': 523} |
| `chromeOtherPssKb` | {'int': 523} |
| `chromeProcesses` | {'int': 523} |
| `chromeProfiles` | {'int': 523} |
| `chromeRendererMaxPssKb` | {'int': 523} |
| `chromeRendererPssKb` | {'int': 523} |
| `chromeRenderers` | {'int': 523} |
| `chromeTabs` | {'int': 523} |
| `chromeTabsProbedProfiles` | {'int': 523} |
| `chromeUtilityPssKb` | {'int': 523} |
| `desktopPssKb` | {'int': 523} |
| `hostPssKb` | {'int': 523} |
| `initMode` | {'str': 523} |
| `kind` | {'str': 523} |
| `memAvailableKb` | {'int': 523} |
| `memTotalKb` | {'int': 523} |
| `memoryTuning` | {'bool': 523} |
| `otherPssKb` | {'int': 523} |
| `processes` | {'int': 523} |
| `pssFallbackProcesses` | {'int': 523} |
| `pssShmemKb` | {'int': 523} |
| `shmemKb` | {'int': 523} |
| `systemdProcesses` | {'int': 523} |
| `systemdPssKb` | {'int': 523} |
| `tmpfsDevShmKb` | {'int': 523} |
| `tmpfsOtherKb` | {'int': 523} |
| `tmpfsRunKb` | {'int': 523} |
| `tmpfsRunUserKb` | {'int': 523} |
| `tmpfsTailnetKb` | {'int': 523} |
| `tmpfsTotalUsedKb` | {'int': 523} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 523} |
| `boundedLogPssKb` | {'int': 523} |
| `boxNodeOtherPssKb` | {'int': 523} |
| `boxSystemPssKb` | {'int': 523} |
| `cookiePersistPssKb` | {'int': 523} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 523} |
| `desktopOtherPssKb` | {'int': 523} |
| `egressTunnelPssKb` | {'int': 523} |
| `execDaemonPrimaryPssKb` | {'int': 523} |
| `execDaemonWindowProcesses` | {'int': 523} |
| `execDaemonWindowPssKb` | {'int': 523} |
| `exitWatchPssKb` | {'int': 523} |
| `kind` | {'str': 523} |
| `memoryTuning` | {'bool': 523} |
| `memoryWatchPssKb` | {'int': 523} |
| `picomPssKb` | {'int': 523} |
| `playwrightServerPssKb` | {'int': 523} |
| `playwrightWorkerPssKb` | {'int': 523} |
| `sandHostPssKb` | {'int': 523} |
| `sessionSyncPssKb` | {'int': 523} |
| `storeFusePssKb` | {'int': 523} |
| `supervisorPssKb` | {'int': 523} |
| `systemdJournaldPssKb` | {'int': 523} |
| `systemdOtherPssKb` | {'int': 523} |
| `trustAnchorsPssKb` | {'int': 523} |
| `uaGovernorPssKb` | {'int': 523} |
| `unrecognizedNodeProcesses` | {'int': 523} |
| `unrecognizedNodePssKb` | {'int': 523} |
| `unrecognizedOtherPssKb` | {'int': 523} |
| `webBotAuthPssKb` | {'int': 523} |
| `websockifyPssKb` | {'int': 523} |
| `windowRouterPssKb` | {'int': 523} |
| `x11vncPssKb` | {'int': 523} |
| `xfcePanelPssKb` | {'int': 523} |
| `xfwm4PssKb` | {'int': 523} |
| `xvfbPssKb` | {'int': 523} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 105} |
| `kind` | {'str': 105} |
| `source` | {'str': 105} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=523 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
