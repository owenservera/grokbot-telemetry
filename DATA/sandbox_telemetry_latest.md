# sandbox_telemetry_parse — 2026-12-28 18:51:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=302980 lines=441
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 195 |
| `process_role_sample` | 195 |
| `store_fuse_start` | 43 |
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
| `chromeBrowserPssKb` | {'int': 195} |
| `chromeGpuPssKb` | {'int': 195} |
| `chromeOtherPssKb` | {'int': 195} |
| `chromeProcesses` | {'int': 195} |
| `chromeProfiles` | {'int': 195} |
| `chromeRendererMaxPssKb` | {'int': 195} |
| `chromeRendererPssKb` | {'int': 195} |
| `chromeRenderers` | {'int': 195} |
| `chromeTabs` | {'int': 195} |
| `chromeTabsProbedProfiles` | {'int': 195} |
| `chromeUtilityPssKb` | {'int': 195} |
| `desktopPssKb` | {'int': 195} |
| `hostPssKb` | {'int': 195} |
| `initMode` | {'str': 195} |
| `kind` | {'str': 195} |
| `memAvailableKb` | {'int': 195} |
| `memTotalKb` | {'int': 195} |
| `memoryTuning` | {'bool': 195} |
| `otherPssKb` | {'int': 195} |
| `processes` | {'int': 195} |
| `pssFallbackProcesses` | {'int': 195} |
| `pssShmemKb` | {'int': 195} |
| `shmemKb` | {'int': 195} |
| `systemdProcesses` | {'int': 195} |
| `systemdPssKb` | {'int': 195} |
| `tmpfsDevShmKb` | {'int': 195} |
| `tmpfsOtherKb` | {'int': 195} |
| `tmpfsRunKb` | {'int': 195} |
| `tmpfsRunUserKb` | {'int': 195} |
| `tmpfsTailnetKb` | {'int': 195} |
| `tmpfsTotalUsedKb` | {'int': 195} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 195} |
| `boundedLogPssKb` | {'int': 195} |
| `boxNodeOtherPssKb` | {'int': 195} |
| `boxSystemPssKb` | {'int': 195} |
| `cookiePersistPssKb` | {'int': 195} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 195} |
| `desktopOtherPssKb` | {'int': 195} |
| `egressTunnelPssKb` | {'int': 195} |
| `execDaemonPrimaryPssKb` | {'int': 195} |
| `execDaemonWindowProcesses` | {'int': 195} |
| `execDaemonWindowPssKb` | {'int': 195} |
| `exitWatchPssKb` | {'int': 195} |
| `kind` | {'str': 195} |
| `memoryTuning` | {'bool': 195} |
| `memoryWatchPssKb` | {'int': 195} |
| `picomPssKb` | {'int': 195} |
| `playwrightServerPssKb` | {'int': 195} |
| `playwrightWorkerPssKb` | {'int': 195} |
| `sandHostPssKb` | {'int': 195} |
| `sessionSyncPssKb` | {'int': 195} |
| `storeFusePssKb` | {'int': 195} |
| `supervisorPssKb` | {'int': 195} |
| `systemdJournaldPssKb` | {'int': 195} |
| `systemdOtherPssKb` | {'int': 195} |
| `trustAnchorsPssKb` | {'int': 195} |
| `uaGovernorPssKb` | {'int': 195} |
| `unrecognizedNodeProcesses` | {'int': 195} |
| `unrecognizedNodePssKb` | {'int': 195} |
| `unrecognizedOtherPssKb` | {'int': 195} |
| `webBotAuthPssKb` | {'int': 195} |
| `websockifyPssKb` | {'int': 195} |
| `windowRouterPssKb` | {'int': 195} |
| `x11vncPssKb` | {'int': 195} |
| `xfcePanelPssKb` | {'int': 195} |
| `xfwm4PssKb` | {'int': 195} |
| `xvfbPssKb` | {'int': 195} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 43} |
| `kind` | {'str': 43} |
| `source` | {'str': 43} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=195 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
