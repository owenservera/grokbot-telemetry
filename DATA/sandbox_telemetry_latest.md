# sandbox_telemetry_parse — 2026-12-30 06:40:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2715282 lines=3851
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1753 |
| `process_role_sample` | 1753 |
| `store_fuse_start` | 337 |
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
| `chromeBrowserPssKb` | {'int': 1753} |
| `chromeGpuPssKb` | {'int': 1753} |
| `chromeOtherPssKb` | {'int': 1753} |
| `chromeProcesses` | {'int': 1753} |
| `chromeProfiles` | {'int': 1753} |
| `chromeRendererMaxPssKb` | {'int': 1753} |
| `chromeRendererPssKb` | {'int': 1753} |
| `chromeRenderers` | {'int': 1753} |
| `chromeTabs` | {'int': 1753} |
| `chromeTabsProbedProfiles` | {'int': 1753} |
| `chromeUtilityPssKb` | {'int': 1753} |
| `desktopPssKb` | {'int': 1753} |
| `hostPssKb` | {'int': 1753} |
| `initMode` | {'str': 1753} |
| `kind` | {'str': 1753} |
| `memAvailableKb` | {'int': 1753} |
| `memTotalKb` | {'int': 1753} |
| `memoryTuning` | {'bool': 1753} |
| `otherPssKb` | {'int': 1753} |
| `processes` | {'int': 1753} |
| `pssFallbackProcesses` | {'int': 1753} |
| `pssShmemKb` | {'int': 1753} |
| `shmemKb` | {'int': 1753} |
| `systemdProcesses` | {'int': 1753} |
| `systemdPssKb` | {'int': 1753} |
| `tmpfsDevShmKb` | {'int': 1753} |
| `tmpfsOtherKb` | {'int': 1753} |
| `tmpfsRunKb` | {'int': 1753} |
| `tmpfsRunUserKb` | {'int': 1753} |
| `tmpfsTailnetKb` | {'int': 1753} |
| `tmpfsTotalUsedKb` | {'int': 1753} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1753} |
| `boundedLogPssKb` | {'int': 1753} |
| `boxNodeOtherPssKb` | {'int': 1753} |
| `boxSystemPssKb` | {'int': 1753} |
| `cookiePersistPssKb` | {'int': 1753} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1753} |
| `desktopOtherPssKb` | {'int': 1753} |
| `egressTunnelPssKb` | {'int': 1753} |
| `execDaemonPrimaryPssKb` | {'int': 1753} |
| `execDaemonWindowProcesses` | {'int': 1753} |
| `execDaemonWindowPssKb` | {'int': 1753} |
| `exitWatchPssKb` | {'int': 1753} |
| `kind` | {'str': 1753} |
| `memoryTuning` | {'bool': 1753} |
| `memoryWatchPssKb` | {'int': 1753} |
| `picomPssKb` | {'int': 1753} |
| `playwrightServerPssKb` | {'int': 1753} |
| `playwrightWorkerPssKb` | {'int': 1753} |
| `sandHostPssKb` | {'int': 1753} |
| `sessionSyncPssKb` | {'int': 1753} |
| `storeFusePssKb` | {'int': 1753} |
| `supervisorPssKb` | {'int': 1753} |
| `systemdJournaldPssKb` | {'int': 1753} |
| `systemdOtherPssKb` | {'int': 1753} |
| `trustAnchorsPssKb` | {'int': 1753} |
| `uaGovernorPssKb` | {'int': 1753} |
| `unrecognizedNodeProcesses` | {'int': 1753} |
| `unrecognizedNodePssKb` | {'int': 1753} |
| `unrecognizedOtherPssKb` | {'int': 1753} |
| `webBotAuthPssKb` | {'int': 1753} |
| `websockifyPssKb` | {'int': 1753} |
| `windowRouterPssKb` | {'int': 1753} |
| `x11vncPssKb` | {'int': 1753} |
| `xfcePanelPssKb` | {'int': 1753} |
| `xfwm4PssKb` | {'int': 1753} |
| `xvfbPssKb` | {'int': 1753} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 337} |
| `kind` | {'str': 337} |
| `source` | {'str': 337} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1753 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
