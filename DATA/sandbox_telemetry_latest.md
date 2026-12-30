# sandbox_telemetry_parse — 2026-12-30 16:54:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3383478 lines=4805
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2184 |
| `process_role_sample` | 2184 |
| `store_fuse_start` | 429 |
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
| `chromeBrowserPssKb` | {'int': 2184} |
| `chromeGpuPssKb` | {'int': 2184} |
| `chromeOtherPssKb` | {'int': 2184} |
| `chromeProcesses` | {'int': 2184} |
| `chromeProfiles` | {'int': 2184} |
| `chromeRendererMaxPssKb` | {'int': 2184} |
| `chromeRendererPssKb` | {'int': 2184} |
| `chromeRenderers` | {'int': 2184} |
| `chromeTabs` | {'int': 2184} |
| `chromeTabsProbedProfiles` | {'int': 2184} |
| `chromeUtilityPssKb` | {'int': 2184} |
| `desktopPssKb` | {'int': 2184} |
| `hostPssKb` | {'int': 2184} |
| `initMode` | {'str': 2184} |
| `kind` | {'str': 2184} |
| `memAvailableKb` | {'int': 2184} |
| `memTotalKb` | {'int': 2184} |
| `memoryTuning` | {'bool': 2184} |
| `otherPssKb` | {'int': 2184} |
| `processes` | {'int': 2184} |
| `pssFallbackProcesses` | {'int': 2184} |
| `pssShmemKb` | {'int': 2184} |
| `shmemKb` | {'int': 2184} |
| `systemdProcesses` | {'int': 2184} |
| `systemdPssKb` | {'int': 2184} |
| `tmpfsDevShmKb` | {'int': 2184} |
| `tmpfsOtherKb` | {'int': 2184} |
| `tmpfsRunKb` | {'int': 2184} |
| `tmpfsRunUserKb` | {'int': 2184} |
| `tmpfsTailnetKb` | {'int': 2184} |
| `tmpfsTotalUsedKb` | {'int': 2184} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2184} |
| `boundedLogPssKb` | {'int': 2184} |
| `boxNodeOtherPssKb` | {'int': 2184} |
| `boxSystemPssKb` | {'int': 2184} |
| `cookiePersistPssKb` | {'int': 2184} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2184} |
| `desktopOtherPssKb` | {'int': 2184} |
| `egressTunnelPssKb` | {'int': 2184} |
| `execDaemonPrimaryPssKb` | {'int': 2184} |
| `execDaemonWindowProcesses` | {'int': 2184} |
| `execDaemonWindowPssKb` | {'int': 2184} |
| `exitWatchPssKb` | {'int': 2184} |
| `kind` | {'str': 2184} |
| `memoryTuning` | {'bool': 2184} |
| `memoryWatchPssKb` | {'int': 2184} |
| `picomPssKb` | {'int': 2184} |
| `playwrightServerPssKb` | {'int': 2184} |
| `playwrightWorkerPssKb` | {'int': 2184} |
| `sandHostPssKb` | {'int': 2184} |
| `sessionSyncPssKb` | {'int': 2184} |
| `storeFusePssKb` | {'int': 2184} |
| `supervisorPssKb` | {'int': 2184} |
| `systemdJournaldPssKb` | {'int': 2184} |
| `systemdOtherPssKb` | {'int': 2184} |
| `trustAnchorsPssKb` | {'int': 2184} |
| `uaGovernorPssKb` | {'int': 2184} |
| `unrecognizedNodeProcesses` | {'int': 2184} |
| `unrecognizedNodePssKb` | {'int': 2184} |
| `unrecognizedOtherPssKb` | {'int': 2184} |
| `webBotAuthPssKb` | {'int': 2184} |
| `websockifyPssKb` | {'int': 2184} |
| `windowRouterPssKb` | {'int': 2184} |
| `x11vncPssKb` | {'int': 2184} |
| `xfcePanelPssKb` | {'int': 2184} |
| `xfwm4PssKb` | {'int': 2184} |
| `xvfbPssKb` | {'int': 2184} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 429} |
| `kind` | {'str': 429} |
| `source` | {'str': 429} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2184 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
