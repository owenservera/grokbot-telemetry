# sandbox_telemetry_parse — 2026-12-29 17:51:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1840907 lines=2621
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1188 |
| `process_role_sample` | 1188 |
| `store_fuse_start` | 237 |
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
| `chromeBrowserPssKb` | {'int': 1188} |
| `chromeGpuPssKb` | {'int': 1188} |
| `chromeOtherPssKb` | {'int': 1188} |
| `chromeProcesses` | {'int': 1188} |
| `chromeProfiles` | {'int': 1188} |
| `chromeRendererMaxPssKb` | {'int': 1188} |
| `chromeRendererPssKb` | {'int': 1188} |
| `chromeRenderers` | {'int': 1188} |
| `chromeTabs` | {'int': 1188} |
| `chromeTabsProbedProfiles` | {'int': 1188} |
| `chromeUtilityPssKb` | {'int': 1188} |
| `desktopPssKb` | {'int': 1188} |
| `hostPssKb` | {'int': 1188} |
| `initMode` | {'str': 1188} |
| `kind` | {'str': 1188} |
| `memAvailableKb` | {'int': 1188} |
| `memTotalKb` | {'int': 1188} |
| `memoryTuning` | {'bool': 1188} |
| `otherPssKb` | {'int': 1188} |
| `processes` | {'int': 1188} |
| `pssFallbackProcesses` | {'int': 1188} |
| `pssShmemKb` | {'int': 1188} |
| `shmemKb` | {'int': 1188} |
| `systemdProcesses` | {'int': 1188} |
| `systemdPssKb` | {'int': 1188} |
| `tmpfsDevShmKb` | {'int': 1188} |
| `tmpfsOtherKb` | {'int': 1188} |
| `tmpfsRunKb` | {'int': 1188} |
| `tmpfsRunUserKb` | {'int': 1188} |
| `tmpfsTailnetKb` | {'int': 1188} |
| `tmpfsTotalUsedKb` | {'int': 1188} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1188} |
| `boundedLogPssKb` | {'int': 1188} |
| `boxNodeOtherPssKb` | {'int': 1188} |
| `boxSystemPssKb` | {'int': 1188} |
| `cookiePersistPssKb` | {'int': 1188} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1188} |
| `desktopOtherPssKb` | {'int': 1188} |
| `egressTunnelPssKb` | {'int': 1188} |
| `execDaemonPrimaryPssKb` | {'int': 1188} |
| `execDaemonWindowProcesses` | {'int': 1188} |
| `execDaemonWindowPssKb` | {'int': 1188} |
| `exitWatchPssKb` | {'int': 1188} |
| `kind` | {'str': 1188} |
| `memoryTuning` | {'bool': 1188} |
| `memoryWatchPssKb` | {'int': 1188} |
| `picomPssKb` | {'int': 1188} |
| `playwrightServerPssKb` | {'int': 1188} |
| `playwrightWorkerPssKb` | {'int': 1188} |
| `sandHostPssKb` | {'int': 1188} |
| `sessionSyncPssKb` | {'int': 1188} |
| `storeFusePssKb` | {'int': 1188} |
| `supervisorPssKb` | {'int': 1188} |
| `systemdJournaldPssKb` | {'int': 1188} |
| `systemdOtherPssKb` | {'int': 1188} |
| `trustAnchorsPssKb` | {'int': 1188} |
| `uaGovernorPssKb` | {'int': 1188} |
| `unrecognizedNodeProcesses` | {'int': 1188} |
| `unrecognizedNodePssKb` | {'int': 1188} |
| `unrecognizedOtherPssKb` | {'int': 1188} |
| `webBotAuthPssKb` | {'int': 1188} |
| `websockifyPssKb` | {'int': 1188} |
| `windowRouterPssKb` | {'int': 1188} |
| `x11vncPssKb` | {'int': 1188} |
| `xfcePanelPssKb` | {'int': 1188} |
| `xfwm4PssKb` | {'int': 1188} |
| `xvfbPssKb` | {'int': 1188} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 237} |
| `kind` | {'str': 237} |
| `source` | {'str': 237} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1188 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
