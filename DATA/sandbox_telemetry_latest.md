# sandbox_telemetry_parse — 2026-12-28 20:49:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=436281 lines=631
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 281 |
| `process_role_sample` | 281 |
| `store_fuse_start` | 61 |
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
| `chromeBrowserPssKb` | {'int': 281} |
| `chromeGpuPssKb` | {'int': 281} |
| `chromeOtherPssKb` | {'int': 281} |
| `chromeProcesses` | {'int': 281} |
| `chromeProfiles` | {'int': 281} |
| `chromeRendererMaxPssKb` | {'int': 281} |
| `chromeRendererPssKb` | {'int': 281} |
| `chromeRenderers` | {'int': 281} |
| `chromeTabs` | {'int': 281} |
| `chromeTabsProbedProfiles` | {'int': 281} |
| `chromeUtilityPssKb` | {'int': 281} |
| `desktopPssKb` | {'int': 281} |
| `hostPssKb` | {'int': 281} |
| `initMode` | {'str': 281} |
| `kind` | {'str': 281} |
| `memAvailableKb` | {'int': 281} |
| `memTotalKb` | {'int': 281} |
| `memoryTuning` | {'bool': 281} |
| `otherPssKb` | {'int': 281} |
| `processes` | {'int': 281} |
| `pssFallbackProcesses` | {'int': 281} |
| `pssShmemKb` | {'int': 281} |
| `shmemKb` | {'int': 281} |
| `systemdProcesses` | {'int': 281} |
| `systemdPssKb` | {'int': 281} |
| `tmpfsDevShmKb` | {'int': 281} |
| `tmpfsOtherKb` | {'int': 281} |
| `tmpfsRunKb` | {'int': 281} |
| `tmpfsRunUserKb` | {'int': 281} |
| `tmpfsTailnetKb` | {'int': 281} |
| `tmpfsTotalUsedKb` | {'int': 281} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 281} |
| `boundedLogPssKb` | {'int': 281} |
| `boxNodeOtherPssKb` | {'int': 281} |
| `boxSystemPssKb` | {'int': 281} |
| `cookiePersistPssKb` | {'int': 281} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 281} |
| `desktopOtherPssKb` | {'int': 281} |
| `egressTunnelPssKb` | {'int': 281} |
| `execDaemonPrimaryPssKb` | {'int': 281} |
| `execDaemonWindowProcesses` | {'int': 281} |
| `execDaemonWindowPssKb` | {'int': 281} |
| `exitWatchPssKb` | {'int': 281} |
| `kind` | {'str': 281} |
| `memoryTuning` | {'bool': 281} |
| `memoryWatchPssKb` | {'int': 281} |
| `picomPssKb` | {'int': 281} |
| `playwrightServerPssKb` | {'int': 281} |
| `playwrightWorkerPssKb` | {'int': 281} |
| `sandHostPssKb` | {'int': 281} |
| `sessionSyncPssKb` | {'int': 281} |
| `storeFusePssKb` | {'int': 281} |
| `supervisorPssKb` | {'int': 281} |
| `systemdJournaldPssKb` | {'int': 281} |
| `systemdOtherPssKb` | {'int': 281} |
| `trustAnchorsPssKb` | {'int': 281} |
| `uaGovernorPssKb` | {'int': 281} |
| `unrecognizedNodeProcesses` | {'int': 281} |
| `unrecognizedNodePssKb` | {'int': 281} |
| `unrecognizedOtherPssKb` | {'int': 281} |
| `webBotAuthPssKb` | {'int': 281} |
| `websockifyPssKb` | {'int': 281} |
| `windowRouterPssKb` | {'int': 281} |
| `x11vncPssKb` | {'int': 281} |
| `xfcePanelPssKb` | {'int': 281} |
| `xfwm4PssKb` | {'int': 281} |
| `xvfbPssKb` | {'int': 281} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 61} |
| `kind` | {'str': 61} |
| `source` | {'str': 61} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=281 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
