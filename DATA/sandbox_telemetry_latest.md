# sandbox_telemetry_parse — 2026-12-29 18:51:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1910567 lines=2719
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1233 |
| `process_role_sample` | 1233 |
| `store_fuse_start` | 245 |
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
| `chromeBrowserPssKb` | {'int': 1233} |
| `chromeGpuPssKb` | {'int': 1233} |
| `chromeOtherPssKb` | {'int': 1233} |
| `chromeProcesses` | {'int': 1233} |
| `chromeProfiles` | {'int': 1233} |
| `chromeRendererMaxPssKb` | {'int': 1233} |
| `chromeRendererPssKb` | {'int': 1233} |
| `chromeRenderers` | {'int': 1233} |
| `chromeTabs` | {'int': 1233} |
| `chromeTabsProbedProfiles` | {'int': 1233} |
| `chromeUtilityPssKb` | {'int': 1233} |
| `desktopPssKb` | {'int': 1233} |
| `hostPssKb` | {'int': 1233} |
| `initMode` | {'str': 1233} |
| `kind` | {'str': 1233} |
| `memAvailableKb` | {'int': 1233} |
| `memTotalKb` | {'int': 1233} |
| `memoryTuning` | {'bool': 1233} |
| `otherPssKb` | {'int': 1233} |
| `processes` | {'int': 1233} |
| `pssFallbackProcesses` | {'int': 1233} |
| `pssShmemKb` | {'int': 1233} |
| `shmemKb` | {'int': 1233} |
| `systemdProcesses` | {'int': 1233} |
| `systemdPssKb` | {'int': 1233} |
| `tmpfsDevShmKb` | {'int': 1233} |
| `tmpfsOtherKb` | {'int': 1233} |
| `tmpfsRunKb` | {'int': 1233} |
| `tmpfsRunUserKb` | {'int': 1233} |
| `tmpfsTailnetKb` | {'int': 1233} |
| `tmpfsTotalUsedKb` | {'int': 1233} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1233} |
| `boundedLogPssKb` | {'int': 1233} |
| `boxNodeOtherPssKb` | {'int': 1233} |
| `boxSystemPssKb` | {'int': 1233} |
| `cookiePersistPssKb` | {'int': 1233} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1233} |
| `desktopOtherPssKb` | {'int': 1233} |
| `egressTunnelPssKb` | {'int': 1233} |
| `execDaemonPrimaryPssKb` | {'int': 1233} |
| `execDaemonWindowProcesses` | {'int': 1233} |
| `execDaemonWindowPssKb` | {'int': 1233} |
| `exitWatchPssKb` | {'int': 1233} |
| `kind` | {'str': 1233} |
| `memoryTuning` | {'bool': 1233} |
| `memoryWatchPssKb` | {'int': 1233} |
| `picomPssKb` | {'int': 1233} |
| `playwrightServerPssKb` | {'int': 1233} |
| `playwrightWorkerPssKb` | {'int': 1233} |
| `sandHostPssKb` | {'int': 1233} |
| `sessionSyncPssKb` | {'int': 1233} |
| `storeFusePssKb` | {'int': 1233} |
| `supervisorPssKb` | {'int': 1233} |
| `systemdJournaldPssKb` | {'int': 1233} |
| `systemdOtherPssKb` | {'int': 1233} |
| `trustAnchorsPssKb` | {'int': 1233} |
| `uaGovernorPssKb` | {'int': 1233} |
| `unrecognizedNodeProcesses` | {'int': 1233} |
| `unrecognizedNodePssKb` | {'int': 1233} |
| `unrecognizedOtherPssKb` | {'int': 1233} |
| `webBotAuthPssKb` | {'int': 1233} |
| `websockifyPssKb` | {'int': 1233} |
| `windowRouterPssKb` | {'int': 1233} |
| `x11vncPssKb` | {'int': 1233} |
| `xfcePanelPssKb` | {'int': 1233} |
| `xfwm4PssKb` | {'int': 1233} |
| `xvfbPssKb` | {'int': 1233} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 245} |
| `kind` | {'str': 245} |
| `source` | {'str': 245} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1233 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
