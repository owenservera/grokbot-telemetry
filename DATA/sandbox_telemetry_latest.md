# sandbox_telemetry_parse — 2026-12-31 00:28:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3875262 lines=5511
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2501 |
| `process_role_sample` | 2501 |
| `store_fuse_start` | 497 |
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
| `chromeBrowserPssKb` | {'int': 2501} |
| `chromeGpuPssKb` | {'int': 2501} |
| `chromeOtherPssKb` | {'int': 2501} |
| `chromeProcesses` | {'int': 2501} |
| `chromeProfiles` | {'int': 2501} |
| `chromeRendererMaxPssKb` | {'int': 2501} |
| `chromeRendererPssKb` | {'int': 2501} |
| `chromeRenderers` | {'int': 2501} |
| `chromeTabs` | {'int': 2501} |
| `chromeTabsProbedProfiles` | {'int': 2501} |
| `chromeUtilityPssKb` | {'int': 2501} |
| `desktopPssKb` | {'int': 2501} |
| `hostPssKb` | {'int': 2501} |
| `initMode` | {'str': 2501} |
| `kind` | {'str': 2501} |
| `memAvailableKb` | {'int': 2501} |
| `memTotalKb` | {'int': 2501} |
| `memoryTuning` | {'bool': 2501} |
| `otherPssKb` | {'int': 2501} |
| `processes` | {'int': 2501} |
| `pssFallbackProcesses` | {'int': 2501} |
| `pssShmemKb` | {'int': 2501} |
| `shmemKb` | {'int': 2501} |
| `systemdProcesses` | {'int': 2501} |
| `systemdPssKb` | {'int': 2501} |
| `tmpfsDevShmKb` | {'int': 2501} |
| `tmpfsOtherKb` | {'int': 2501} |
| `tmpfsRunKb` | {'int': 2501} |
| `tmpfsRunUserKb` | {'int': 2501} |
| `tmpfsTailnetKb` | {'int': 2501} |
| `tmpfsTotalUsedKb` | {'int': 2501} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2501} |
| `boundedLogPssKb` | {'int': 2501} |
| `boxNodeOtherPssKb` | {'int': 2501} |
| `boxSystemPssKb` | {'int': 2501} |
| `cookiePersistPssKb` | {'int': 2501} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2501} |
| `desktopOtherPssKb` | {'int': 2501} |
| `egressTunnelPssKb` | {'int': 2501} |
| `execDaemonPrimaryPssKb` | {'int': 2501} |
| `execDaemonWindowProcesses` | {'int': 2501} |
| `execDaemonWindowPssKb` | {'int': 2501} |
| `exitWatchPssKb` | {'int': 2501} |
| `kind` | {'str': 2501} |
| `memoryTuning` | {'bool': 2501} |
| `memoryWatchPssKb` | {'int': 2501} |
| `picomPssKb` | {'int': 2501} |
| `playwrightServerPssKb` | {'int': 2501} |
| `playwrightWorkerPssKb` | {'int': 2501} |
| `sandHostPssKb` | {'int': 2501} |
| `sessionSyncPssKb` | {'int': 2501} |
| `storeFusePssKb` | {'int': 2501} |
| `supervisorPssKb` | {'int': 2501} |
| `systemdJournaldPssKb` | {'int': 2501} |
| `systemdOtherPssKb` | {'int': 2501} |
| `trustAnchorsPssKb` | {'int': 2501} |
| `uaGovernorPssKb` | {'int': 2501} |
| `unrecognizedNodeProcesses` | {'int': 2501} |
| `unrecognizedNodePssKb` | {'int': 2501} |
| `unrecognizedOtherPssKb` | {'int': 2501} |
| `webBotAuthPssKb` | {'int': 2501} |
| `websockifyPssKb` | {'int': 2501} |
| `windowRouterPssKb` | {'int': 2501} |
| `x11vncPssKb` | {'int': 2501} |
| `xfcePanelPssKb` | {'int': 2501} |
| `xfwm4PssKb` | {'int': 2501} |
| `xvfbPssKb` | {'int': 2501} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 497} |
| `kind` | {'str': 497} |
| `source` | {'str': 497} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2501 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
