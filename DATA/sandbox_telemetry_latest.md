# sandbox_telemetry_parse — 2026-12-30 04:13:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2528564 lines=3594
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1632 |
| `process_role_sample` | 1632 |
| `store_fuse_start` | 322 |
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
| `chromeBrowserPssKb` | {'int': 1632} |
| `chromeGpuPssKb` | {'int': 1632} |
| `chromeOtherPssKb` | {'int': 1632} |
| `chromeProcesses` | {'int': 1632} |
| `chromeProfiles` | {'int': 1632} |
| `chromeRendererMaxPssKb` | {'int': 1632} |
| `chromeRendererPssKb` | {'int': 1632} |
| `chromeRenderers` | {'int': 1632} |
| `chromeTabs` | {'int': 1632} |
| `chromeTabsProbedProfiles` | {'int': 1632} |
| `chromeUtilityPssKb` | {'int': 1632} |
| `desktopPssKb` | {'int': 1632} |
| `hostPssKb` | {'int': 1632} |
| `initMode` | {'str': 1632} |
| `kind` | {'str': 1632} |
| `memAvailableKb` | {'int': 1632} |
| `memTotalKb` | {'int': 1632} |
| `memoryTuning` | {'bool': 1632} |
| `otherPssKb` | {'int': 1632} |
| `processes` | {'int': 1632} |
| `pssFallbackProcesses` | {'int': 1632} |
| `pssShmemKb` | {'int': 1632} |
| `shmemKb` | {'int': 1632} |
| `systemdProcesses` | {'int': 1632} |
| `systemdPssKb` | {'int': 1632} |
| `tmpfsDevShmKb` | {'int': 1632} |
| `tmpfsOtherKb` | {'int': 1632} |
| `tmpfsRunKb` | {'int': 1632} |
| `tmpfsRunUserKb` | {'int': 1632} |
| `tmpfsTailnetKb` | {'int': 1632} |
| `tmpfsTotalUsedKb` | {'int': 1632} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1632} |
| `boundedLogPssKb` | {'int': 1632} |
| `boxNodeOtherPssKb` | {'int': 1632} |
| `boxSystemPssKb` | {'int': 1632} |
| `cookiePersistPssKb` | {'int': 1632} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1632} |
| `desktopOtherPssKb` | {'int': 1632} |
| `egressTunnelPssKb` | {'int': 1632} |
| `execDaemonPrimaryPssKb` | {'int': 1632} |
| `execDaemonWindowProcesses` | {'int': 1632} |
| `execDaemonWindowPssKb` | {'int': 1632} |
| `exitWatchPssKb` | {'int': 1632} |
| `kind` | {'str': 1632} |
| `memoryTuning` | {'bool': 1632} |
| `memoryWatchPssKb` | {'int': 1632} |
| `picomPssKb` | {'int': 1632} |
| `playwrightServerPssKb` | {'int': 1632} |
| `playwrightWorkerPssKb` | {'int': 1632} |
| `sandHostPssKb` | {'int': 1632} |
| `sessionSyncPssKb` | {'int': 1632} |
| `storeFusePssKb` | {'int': 1632} |
| `supervisorPssKb` | {'int': 1632} |
| `systemdJournaldPssKb` | {'int': 1632} |
| `systemdOtherPssKb` | {'int': 1632} |
| `trustAnchorsPssKb` | {'int': 1632} |
| `uaGovernorPssKb` | {'int': 1632} |
| `unrecognizedNodeProcesses` | {'int': 1632} |
| `unrecognizedNodePssKb` | {'int': 1632} |
| `unrecognizedOtherPssKb` | {'int': 1632} |
| `webBotAuthPssKb` | {'int': 1632} |
| `websockifyPssKb` | {'int': 1632} |
| `windowRouterPssKb` | {'int': 1632} |
| `x11vncPssKb` | {'int': 1632} |
| `xfcePanelPssKb` | {'int': 1632} |
| `xfwm4PssKb` | {'int': 1632} |
| `xvfbPssKb` | {'int': 1632} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 322} |
| `kind` | {'str': 322} |
| `source` | {'str': 322} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1632 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
