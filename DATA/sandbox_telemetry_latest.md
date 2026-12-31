# sandbox_telemetry_parse — 2026-12-31 07:28:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4326345 lines=6155
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2792 |
| `process_role_sample` | 2792 |
| `store_fuse_start` | 559 |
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
| `chromeBrowserPssKb` | {'int': 2792} |
| `chromeGpuPssKb` | {'int': 2792} |
| `chromeOtherPssKb` | {'int': 2792} |
| `chromeProcesses` | {'int': 2792} |
| `chromeProfiles` | {'int': 2792} |
| `chromeRendererMaxPssKb` | {'int': 2792} |
| `chromeRendererPssKb` | {'int': 2792} |
| `chromeRenderers` | {'int': 2792} |
| `chromeTabs` | {'int': 2792} |
| `chromeTabsProbedProfiles` | {'int': 2792} |
| `chromeUtilityPssKb` | {'int': 2792} |
| `desktopPssKb` | {'int': 2792} |
| `hostPssKb` | {'int': 2792} |
| `initMode` | {'str': 2792} |
| `kind` | {'str': 2792} |
| `memAvailableKb` | {'int': 2792} |
| `memTotalKb` | {'int': 2792} |
| `memoryTuning` | {'bool': 2792} |
| `otherPssKb` | {'int': 2792} |
| `processes` | {'int': 2792} |
| `pssFallbackProcesses` | {'int': 2792} |
| `pssShmemKb` | {'int': 2792} |
| `shmemKb` | {'int': 2792} |
| `systemdProcesses` | {'int': 2792} |
| `systemdPssKb` | {'int': 2792} |
| `tmpfsDevShmKb` | {'int': 2792} |
| `tmpfsOtherKb` | {'int': 2792} |
| `tmpfsRunKb` | {'int': 2792} |
| `tmpfsRunUserKb` | {'int': 2792} |
| `tmpfsTailnetKb` | {'int': 2792} |
| `tmpfsTotalUsedKb` | {'int': 2792} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2792} |
| `boundedLogPssKb` | {'int': 2792} |
| `boxNodeOtherPssKb` | {'int': 2792} |
| `boxSystemPssKb` | {'int': 2792} |
| `cookiePersistPssKb` | {'int': 2792} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2792} |
| `desktopOtherPssKb` | {'int': 2792} |
| `egressTunnelPssKb` | {'int': 2792} |
| `execDaemonPrimaryPssKb` | {'int': 2792} |
| `execDaemonWindowProcesses` | {'int': 2792} |
| `execDaemonWindowPssKb` | {'int': 2792} |
| `exitWatchPssKb` | {'int': 2792} |
| `kind` | {'str': 2792} |
| `memoryTuning` | {'bool': 2792} |
| `memoryWatchPssKb` | {'int': 2792} |
| `picomPssKb` | {'int': 2792} |
| `playwrightServerPssKb` | {'int': 2792} |
| `playwrightWorkerPssKb` | {'int': 2792} |
| `sandHostPssKb` | {'int': 2792} |
| `sessionSyncPssKb` | {'int': 2792} |
| `storeFusePssKb` | {'int': 2792} |
| `supervisorPssKb` | {'int': 2792} |
| `systemdJournaldPssKb` | {'int': 2792} |
| `systemdOtherPssKb` | {'int': 2792} |
| `trustAnchorsPssKb` | {'int': 2792} |
| `uaGovernorPssKb` | {'int': 2792} |
| `unrecognizedNodeProcesses` | {'int': 2792} |
| `unrecognizedNodePssKb` | {'int': 2792} |
| `unrecognizedOtherPssKb` | {'int': 2792} |
| `webBotAuthPssKb` | {'int': 2792} |
| `websockifyPssKb` | {'int': 2792} |
| `windowRouterPssKb` | {'int': 2792} |
| `x11vncPssKb` | {'int': 2792} |
| `xfcePanelPssKb` | {'int': 2792} |
| `xfwm4PssKb` | {'int': 2792} |
| `xvfbPssKb` | {'int': 2792} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 559} |
| `kind` | {'str': 559} |
| `source` | {'str': 559} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2792 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
