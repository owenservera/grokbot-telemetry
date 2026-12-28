# sandbox_telemetry_parse — 2026-12-28 17:28:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=217416 lines=314
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 140 |
| `process_role_sample` | 140 |
| `store_fuse_start` | 26 |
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
| `chromeBrowserPssKb` | {'int': 140} |
| `chromeGpuPssKb` | {'int': 140} |
| `chromeOtherPssKb` | {'int': 140} |
| `chromeProcesses` | {'int': 140} |
| `chromeProfiles` | {'int': 140} |
| `chromeRendererMaxPssKb` | {'int': 140} |
| `chromeRendererPssKb` | {'int': 140} |
| `chromeRenderers` | {'int': 140} |
| `chromeTabs` | {'int': 140} |
| `chromeTabsProbedProfiles` | {'int': 140} |
| `chromeUtilityPssKb` | {'int': 140} |
| `desktopPssKb` | {'int': 140} |
| `hostPssKb` | {'int': 140} |
| `initMode` | {'str': 140} |
| `kind` | {'str': 140} |
| `memAvailableKb` | {'int': 140} |
| `memTotalKb` | {'int': 140} |
| `memoryTuning` | {'bool': 140} |
| `otherPssKb` | {'int': 140} |
| `processes` | {'int': 140} |
| `pssFallbackProcesses` | {'int': 140} |
| `pssShmemKb` | {'int': 140} |
| `shmemKb` | {'int': 140} |
| `systemdProcesses` | {'int': 140} |
| `systemdPssKb` | {'int': 140} |
| `tmpfsDevShmKb` | {'int': 140} |
| `tmpfsOtherKb` | {'int': 140} |
| `tmpfsRunKb` | {'int': 140} |
| `tmpfsRunUserKb` | {'int': 140} |
| `tmpfsTailnetKb` | {'int': 140} |
| `tmpfsTotalUsedKb` | {'int': 140} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 140} |
| `boundedLogPssKb` | {'int': 140} |
| `boxNodeOtherPssKb` | {'int': 140} |
| `boxSystemPssKb` | {'int': 140} |
| `cookiePersistPssKb` | {'int': 140} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 140} |
| `desktopOtherPssKb` | {'int': 140} |
| `egressTunnelPssKb` | {'int': 140} |
| `execDaemonPrimaryPssKb` | {'int': 140} |
| `execDaemonWindowProcesses` | {'int': 140} |
| `execDaemonWindowPssKb` | {'int': 140} |
| `exitWatchPssKb` | {'int': 140} |
| `kind` | {'str': 140} |
| `memoryTuning` | {'bool': 140} |
| `memoryWatchPssKb` | {'int': 140} |
| `picomPssKb` | {'int': 140} |
| `playwrightServerPssKb` | {'int': 140} |
| `playwrightWorkerPssKb` | {'int': 140} |
| `sandHostPssKb` | {'int': 140} |
| `sessionSyncPssKb` | {'int': 140} |
| `storeFusePssKb` | {'int': 140} |
| `supervisorPssKb` | {'int': 140} |
| `systemdJournaldPssKb` | {'int': 140} |
| `systemdOtherPssKb` | {'int': 140} |
| `trustAnchorsPssKb` | {'int': 140} |
| `uaGovernorPssKb` | {'int': 140} |
| `unrecognizedNodeProcesses` | {'int': 140} |
| `unrecognizedNodePssKb` | {'int': 140} |
| `unrecognizedOtherPssKb` | {'int': 140} |
| `webBotAuthPssKb` | {'int': 140} |
| `websockifyPssKb` | {'int': 140} |
| `windowRouterPssKb` | {'int': 140} |
| `x11vncPssKb` | {'int': 140} |
| `xfcePanelPssKb` | {'int': 140} |
| `xfwm4PssKb` | {'int': 140} |
| `xvfbPssKb` | {'int': 140} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 26} |
| `kind` | {'str': 26} |
| `source` | {'str': 26} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=140 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
