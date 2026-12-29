# sandbox_telemetry_parse — 2026-12-29 04:43:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=984566 lines=1405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 635 |
| `process_role_sample` | 635 |
| `store_fuse_start` | 127 |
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
| `chromeBrowserPssKb` | {'int': 635} |
| `chromeGpuPssKb` | {'int': 635} |
| `chromeOtherPssKb` | {'int': 635} |
| `chromeProcesses` | {'int': 635} |
| `chromeProfiles` | {'int': 635} |
| `chromeRendererMaxPssKb` | {'int': 635} |
| `chromeRendererPssKb` | {'int': 635} |
| `chromeRenderers` | {'int': 635} |
| `chromeTabs` | {'int': 635} |
| `chromeTabsProbedProfiles` | {'int': 635} |
| `chromeUtilityPssKb` | {'int': 635} |
| `desktopPssKb` | {'int': 635} |
| `hostPssKb` | {'int': 635} |
| `initMode` | {'str': 635} |
| `kind` | {'str': 635} |
| `memAvailableKb` | {'int': 635} |
| `memTotalKb` | {'int': 635} |
| `memoryTuning` | {'bool': 635} |
| `otherPssKb` | {'int': 635} |
| `processes` | {'int': 635} |
| `pssFallbackProcesses` | {'int': 635} |
| `pssShmemKb` | {'int': 635} |
| `shmemKb` | {'int': 635} |
| `systemdProcesses` | {'int': 635} |
| `systemdPssKb` | {'int': 635} |
| `tmpfsDevShmKb` | {'int': 635} |
| `tmpfsOtherKb` | {'int': 635} |
| `tmpfsRunKb` | {'int': 635} |
| `tmpfsRunUserKb` | {'int': 635} |
| `tmpfsTailnetKb` | {'int': 635} |
| `tmpfsTotalUsedKb` | {'int': 635} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 635} |
| `boundedLogPssKb` | {'int': 635} |
| `boxNodeOtherPssKb` | {'int': 635} |
| `boxSystemPssKb` | {'int': 635} |
| `cookiePersistPssKb` | {'int': 635} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 635} |
| `desktopOtherPssKb` | {'int': 635} |
| `egressTunnelPssKb` | {'int': 635} |
| `execDaemonPrimaryPssKb` | {'int': 635} |
| `execDaemonWindowProcesses` | {'int': 635} |
| `execDaemonWindowPssKb` | {'int': 635} |
| `exitWatchPssKb` | {'int': 635} |
| `kind` | {'str': 635} |
| `memoryTuning` | {'bool': 635} |
| `memoryWatchPssKb` | {'int': 635} |
| `picomPssKb` | {'int': 635} |
| `playwrightServerPssKb` | {'int': 635} |
| `playwrightWorkerPssKb` | {'int': 635} |
| `sandHostPssKb` | {'int': 635} |
| `sessionSyncPssKb` | {'int': 635} |
| `storeFusePssKb` | {'int': 635} |
| `supervisorPssKb` | {'int': 635} |
| `systemdJournaldPssKb` | {'int': 635} |
| `systemdOtherPssKb` | {'int': 635} |
| `trustAnchorsPssKb` | {'int': 635} |
| `uaGovernorPssKb` | {'int': 635} |
| `unrecognizedNodeProcesses` | {'int': 635} |
| `unrecognizedNodePssKb` | {'int': 635} |
| `unrecognizedOtherPssKb` | {'int': 635} |
| `webBotAuthPssKb` | {'int': 635} |
| `websockifyPssKb` | {'int': 635} |
| `windowRouterPssKb` | {'int': 635} |
| `x11vncPssKb` | {'int': 635} |
| `xfcePanelPssKb` | {'int': 635} |
| `xfwm4PssKb` | {'int': 635} |
| `xvfbPssKb` | {'int': 635} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 127} |
| `kind` | {'str': 127} |
| `source` | {'str': 127} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=635 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
