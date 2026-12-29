# sandbox_telemetry_parse — 2026-12-29 21:21:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2082503 lines=2962
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1344 |
| `process_role_sample` | 1344 |
| `store_fuse_start` | 266 |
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
| `chromeBrowserPssKb` | {'int': 1344} |
| `chromeGpuPssKb` | {'int': 1344} |
| `chromeOtherPssKb` | {'int': 1344} |
| `chromeProcesses` | {'int': 1344} |
| `chromeProfiles` | {'int': 1344} |
| `chromeRendererMaxPssKb` | {'int': 1344} |
| `chromeRendererPssKb` | {'int': 1344} |
| `chromeRenderers` | {'int': 1344} |
| `chromeTabs` | {'int': 1344} |
| `chromeTabsProbedProfiles` | {'int': 1344} |
| `chromeUtilityPssKb` | {'int': 1344} |
| `desktopPssKb` | {'int': 1344} |
| `hostPssKb` | {'int': 1344} |
| `initMode` | {'str': 1344} |
| `kind` | {'str': 1344} |
| `memAvailableKb` | {'int': 1344} |
| `memTotalKb` | {'int': 1344} |
| `memoryTuning` | {'bool': 1344} |
| `otherPssKb` | {'int': 1344} |
| `processes` | {'int': 1344} |
| `pssFallbackProcesses` | {'int': 1344} |
| `pssShmemKb` | {'int': 1344} |
| `shmemKb` | {'int': 1344} |
| `systemdProcesses` | {'int': 1344} |
| `systemdPssKb` | {'int': 1344} |
| `tmpfsDevShmKb` | {'int': 1344} |
| `tmpfsOtherKb` | {'int': 1344} |
| `tmpfsRunKb` | {'int': 1344} |
| `tmpfsRunUserKb` | {'int': 1344} |
| `tmpfsTailnetKb` | {'int': 1344} |
| `tmpfsTotalUsedKb` | {'int': 1344} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1344} |
| `boundedLogPssKb` | {'int': 1344} |
| `boxNodeOtherPssKb` | {'int': 1344} |
| `boxSystemPssKb` | {'int': 1344} |
| `cookiePersistPssKb` | {'int': 1344} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1344} |
| `desktopOtherPssKb` | {'int': 1344} |
| `egressTunnelPssKb` | {'int': 1344} |
| `execDaemonPrimaryPssKb` | {'int': 1344} |
| `execDaemonWindowProcesses` | {'int': 1344} |
| `execDaemonWindowPssKb` | {'int': 1344} |
| `exitWatchPssKb` | {'int': 1344} |
| `kind` | {'str': 1344} |
| `memoryTuning` | {'bool': 1344} |
| `memoryWatchPssKb` | {'int': 1344} |
| `picomPssKb` | {'int': 1344} |
| `playwrightServerPssKb` | {'int': 1344} |
| `playwrightWorkerPssKb` | {'int': 1344} |
| `sandHostPssKb` | {'int': 1344} |
| `sessionSyncPssKb` | {'int': 1344} |
| `storeFusePssKb` | {'int': 1344} |
| `supervisorPssKb` | {'int': 1344} |
| `systemdJournaldPssKb` | {'int': 1344} |
| `systemdOtherPssKb` | {'int': 1344} |
| `trustAnchorsPssKb` | {'int': 1344} |
| `uaGovernorPssKb` | {'int': 1344} |
| `unrecognizedNodeProcesses` | {'int': 1344} |
| `unrecognizedNodePssKb` | {'int': 1344} |
| `unrecognizedOtherPssKb` | {'int': 1344} |
| `webBotAuthPssKb` | {'int': 1344} |
| `websockifyPssKb` | {'int': 1344} |
| `windowRouterPssKb` | {'int': 1344} |
| `x11vncPssKb` | {'int': 1344} |
| `xfcePanelPssKb` | {'int': 1344} |
| `xfwm4PssKb` | {'int': 1344} |
| `xvfbPssKb` | {'int': 1344} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 266} |
| `kind` | {'str': 266} |
| `source` | {'str': 266} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1344 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
