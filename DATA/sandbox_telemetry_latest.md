# sandbox_telemetry_parse — 2026-12-31 04:12:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4109568 lines=5849
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2652 |
| `process_role_sample` | 2652 |
| `store_fuse_start` | 533 |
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
| `chromeBrowserPssKb` | {'int': 2652} |
| `chromeGpuPssKb` | {'int': 2652} |
| `chromeOtherPssKb` | {'int': 2652} |
| `chromeProcesses` | {'int': 2652} |
| `chromeProfiles` | {'int': 2652} |
| `chromeRendererMaxPssKb` | {'int': 2652} |
| `chromeRendererPssKb` | {'int': 2652} |
| `chromeRenderers` | {'int': 2652} |
| `chromeTabs` | {'int': 2652} |
| `chromeTabsProbedProfiles` | {'int': 2652} |
| `chromeUtilityPssKb` | {'int': 2652} |
| `desktopPssKb` | {'int': 2652} |
| `hostPssKb` | {'int': 2652} |
| `initMode` | {'str': 2652} |
| `kind` | {'str': 2652} |
| `memAvailableKb` | {'int': 2652} |
| `memTotalKb` | {'int': 2652} |
| `memoryTuning` | {'bool': 2652} |
| `otherPssKb` | {'int': 2652} |
| `processes` | {'int': 2652} |
| `pssFallbackProcesses` | {'int': 2652} |
| `pssShmemKb` | {'int': 2652} |
| `shmemKb` | {'int': 2652} |
| `systemdProcesses` | {'int': 2652} |
| `systemdPssKb` | {'int': 2652} |
| `tmpfsDevShmKb` | {'int': 2652} |
| `tmpfsOtherKb` | {'int': 2652} |
| `tmpfsRunKb` | {'int': 2652} |
| `tmpfsRunUserKb` | {'int': 2652} |
| `tmpfsTailnetKb` | {'int': 2652} |
| `tmpfsTotalUsedKb` | {'int': 2652} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2652} |
| `boundedLogPssKb` | {'int': 2652} |
| `boxNodeOtherPssKb` | {'int': 2652} |
| `boxSystemPssKb` | {'int': 2652} |
| `cookiePersistPssKb` | {'int': 2652} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2652} |
| `desktopOtherPssKb` | {'int': 2652} |
| `egressTunnelPssKb` | {'int': 2652} |
| `execDaemonPrimaryPssKb` | {'int': 2652} |
| `execDaemonWindowProcesses` | {'int': 2652} |
| `execDaemonWindowPssKb` | {'int': 2652} |
| `exitWatchPssKb` | {'int': 2652} |
| `kind` | {'str': 2652} |
| `memoryTuning` | {'bool': 2652} |
| `memoryWatchPssKb` | {'int': 2652} |
| `picomPssKb` | {'int': 2652} |
| `playwrightServerPssKb` | {'int': 2652} |
| `playwrightWorkerPssKb` | {'int': 2652} |
| `sandHostPssKb` | {'int': 2652} |
| `sessionSyncPssKb` | {'int': 2652} |
| `storeFusePssKb` | {'int': 2652} |
| `supervisorPssKb` | {'int': 2652} |
| `systemdJournaldPssKb` | {'int': 2652} |
| `systemdOtherPssKb` | {'int': 2652} |
| `trustAnchorsPssKb` | {'int': 2652} |
| `uaGovernorPssKb` | {'int': 2652} |
| `unrecognizedNodeProcesses` | {'int': 2652} |
| `unrecognizedNodePssKb` | {'int': 2652} |
| `unrecognizedOtherPssKb` | {'int': 2652} |
| `webBotAuthPssKb` | {'int': 2652} |
| `websockifyPssKb` | {'int': 2652} |
| `windowRouterPssKb` | {'int': 2652} |
| `x11vncPssKb` | {'int': 2652} |
| `xfcePanelPssKb` | {'int': 2652} |
| `xfwm4PssKb` | {'int': 2652} |
| `xvfbPssKb` | {'int': 2652} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 533} |
| `kind` | {'str': 533} |
| `source` | {'str': 533} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2652 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
