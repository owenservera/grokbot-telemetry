# sandbox_telemetry_parse — 2026-12-29 15:03:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1643229 lines=2347
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1060 |
| `process_role_sample` | 1060 |
| `store_fuse_start` | 219 |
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
| `chromeBrowserPssKb` | {'int': 1060} |
| `chromeGpuPssKb` | {'int': 1060} |
| `chromeOtherPssKb` | {'int': 1060} |
| `chromeProcesses` | {'int': 1060} |
| `chromeProfiles` | {'int': 1060} |
| `chromeRendererMaxPssKb` | {'int': 1060} |
| `chromeRendererPssKb` | {'int': 1060} |
| `chromeRenderers` | {'int': 1060} |
| `chromeTabs` | {'int': 1060} |
| `chromeTabsProbedProfiles` | {'int': 1060} |
| `chromeUtilityPssKb` | {'int': 1060} |
| `desktopPssKb` | {'int': 1060} |
| `hostPssKb` | {'int': 1060} |
| `initMode` | {'str': 1060} |
| `kind` | {'str': 1060} |
| `memAvailableKb` | {'int': 1060} |
| `memTotalKb` | {'int': 1060} |
| `memoryTuning` | {'bool': 1060} |
| `otherPssKb` | {'int': 1060} |
| `processes` | {'int': 1060} |
| `pssFallbackProcesses` | {'int': 1060} |
| `pssShmemKb` | {'int': 1060} |
| `shmemKb` | {'int': 1060} |
| `systemdProcesses` | {'int': 1060} |
| `systemdPssKb` | {'int': 1060} |
| `tmpfsDevShmKb` | {'int': 1060} |
| `tmpfsOtherKb` | {'int': 1060} |
| `tmpfsRunKb` | {'int': 1060} |
| `tmpfsRunUserKb` | {'int': 1060} |
| `tmpfsTailnetKb` | {'int': 1060} |
| `tmpfsTotalUsedKb` | {'int': 1060} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1060} |
| `boundedLogPssKb` | {'int': 1060} |
| `boxNodeOtherPssKb` | {'int': 1060} |
| `boxSystemPssKb` | {'int': 1060} |
| `cookiePersistPssKb` | {'int': 1060} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1060} |
| `desktopOtherPssKb` | {'int': 1060} |
| `egressTunnelPssKb` | {'int': 1060} |
| `execDaemonPrimaryPssKb` | {'int': 1060} |
| `execDaemonWindowProcesses` | {'int': 1060} |
| `execDaemonWindowPssKb` | {'int': 1060} |
| `exitWatchPssKb` | {'int': 1060} |
| `kind` | {'str': 1060} |
| `memoryTuning` | {'bool': 1060} |
| `memoryWatchPssKb` | {'int': 1060} |
| `picomPssKb` | {'int': 1060} |
| `playwrightServerPssKb` | {'int': 1060} |
| `playwrightWorkerPssKb` | {'int': 1060} |
| `sandHostPssKb` | {'int': 1060} |
| `sessionSyncPssKb` | {'int': 1060} |
| `storeFusePssKb` | {'int': 1060} |
| `supervisorPssKb` | {'int': 1060} |
| `systemdJournaldPssKb` | {'int': 1060} |
| `systemdOtherPssKb` | {'int': 1060} |
| `trustAnchorsPssKb` | {'int': 1060} |
| `uaGovernorPssKb` | {'int': 1060} |
| `unrecognizedNodeProcesses` | {'int': 1060} |
| `unrecognizedNodePssKb` | {'int': 1060} |
| `unrecognizedOtherPssKb` | {'int': 1060} |
| `webBotAuthPssKb` | {'int': 1060} |
| `websockifyPssKb` | {'int': 1060} |
| `windowRouterPssKb` | {'int': 1060} |
| `x11vncPssKb` | {'int': 1060} |
| `xfcePanelPssKb` | {'int': 1060} |
| `xfwm4PssKb` | {'int': 1060} |
| `xvfbPssKb` | {'int': 1060} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 219} |
| `kind` | {'str': 219} |
| `source` | {'str': 219} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1060 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
