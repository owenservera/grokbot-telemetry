# sandbox_telemetry_parse — 2026-12-31 12:11:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4639344 lines=6600
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2994 |
| `process_role_sample` | 2994 |
| `store_fuse_start` | 600 |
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
| `chromeBrowserPssKb` | {'int': 2994} |
| `chromeGpuPssKb` | {'int': 2994} |
| `chromeOtherPssKb` | {'int': 2994} |
| `chromeProcesses` | {'int': 2994} |
| `chromeProfiles` | {'int': 2994} |
| `chromeRendererMaxPssKb` | {'int': 2994} |
| `chromeRendererPssKb` | {'int': 2994} |
| `chromeRenderers` | {'int': 2994} |
| `chromeTabs` | {'int': 2994} |
| `chromeTabsProbedProfiles` | {'int': 2994} |
| `chromeUtilityPssKb` | {'int': 2994} |
| `desktopPssKb` | {'int': 2994} |
| `hostPssKb` | {'int': 2994} |
| `initMode` | {'str': 2994} |
| `kind` | {'str': 2994} |
| `memAvailableKb` | {'int': 2994} |
| `memTotalKb` | {'int': 2994} |
| `memoryTuning` | {'bool': 2994} |
| `otherPssKb` | {'int': 2994} |
| `processes` | {'int': 2994} |
| `pssFallbackProcesses` | {'int': 2994} |
| `pssShmemKb` | {'int': 2994} |
| `shmemKb` | {'int': 2994} |
| `systemdProcesses` | {'int': 2994} |
| `systemdPssKb` | {'int': 2994} |
| `tmpfsDevShmKb` | {'int': 2994} |
| `tmpfsOtherKb` | {'int': 2994} |
| `tmpfsRunKb` | {'int': 2994} |
| `tmpfsRunUserKb` | {'int': 2994} |
| `tmpfsTailnetKb` | {'int': 2994} |
| `tmpfsTotalUsedKb` | {'int': 2994} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2994} |
| `boundedLogPssKb` | {'int': 2994} |
| `boxNodeOtherPssKb` | {'int': 2994} |
| `boxSystemPssKb` | {'int': 2994} |
| `cookiePersistPssKb` | {'int': 2994} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2994} |
| `desktopOtherPssKb` | {'int': 2994} |
| `egressTunnelPssKb` | {'int': 2994} |
| `execDaemonPrimaryPssKb` | {'int': 2994} |
| `execDaemonWindowProcesses` | {'int': 2994} |
| `execDaemonWindowPssKb` | {'int': 2994} |
| `exitWatchPssKb` | {'int': 2994} |
| `kind` | {'str': 2994} |
| `memoryTuning` | {'bool': 2994} |
| `memoryWatchPssKb` | {'int': 2994} |
| `picomPssKb` | {'int': 2994} |
| `playwrightServerPssKb` | {'int': 2994} |
| `playwrightWorkerPssKb` | {'int': 2994} |
| `sandHostPssKb` | {'int': 2994} |
| `sessionSyncPssKb` | {'int': 2994} |
| `storeFusePssKb` | {'int': 2994} |
| `supervisorPssKb` | {'int': 2994} |
| `systemdJournaldPssKb` | {'int': 2994} |
| `systemdOtherPssKb` | {'int': 2994} |
| `trustAnchorsPssKb` | {'int': 2994} |
| `uaGovernorPssKb` | {'int': 2994} |
| `unrecognizedNodeProcesses` | {'int': 2994} |
| `unrecognizedNodePssKb` | {'int': 2994} |
| `unrecognizedOtherPssKb` | {'int': 2994} |
| `webBotAuthPssKb` | {'int': 2994} |
| `websockifyPssKb` | {'int': 2994} |
| `windowRouterPssKb` | {'int': 2994} |
| `x11vncPssKb` | {'int': 2994} |
| `xfcePanelPssKb` | {'int': 2994} |
| `xfwm4PssKb` | {'int': 2994} |
| `xvfbPssKb` | {'int': 2994} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 600} |
| `kind` | {'str': 600} |
| `source` | {'str': 600} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2994 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
