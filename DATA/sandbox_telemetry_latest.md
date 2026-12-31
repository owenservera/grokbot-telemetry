# sandbox_telemetry_parse — 2026-12-31 23:36:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5355314 lines=7639
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3455 |
| `process_role_sample` | 3455 |
| `store_fuse_start` | 717 |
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
| `chromeBrowserPssKb` | {'int': 3455} |
| `chromeGpuPssKb` | {'int': 3455} |
| `chromeOtherPssKb` | {'int': 3455} |
| `chromeProcesses` | {'int': 3455} |
| `chromeProfiles` | {'int': 3455} |
| `chromeRendererMaxPssKb` | {'int': 3455} |
| `chromeRendererPssKb` | {'int': 3455} |
| `chromeRenderers` | {'int': 3455} |
| `chromeTabs` | {'int': 3455} |
| `chromeTabsProbedProfiles` | {'int': 3455} |
| `chromeUtilityPssKb` | {'int': 3455} |
| `desktopPssKb` | {'int': 3455} |
| `hostPssKb` | {'int': 3455} |
| `initMode` | {'str': 3455} |
| `kind` | {'str': 3455} |
| `memAvailableKb` | {'int': 3455} |
| `memTotalKb` | {'int': 3455} |
| `memoryTuning` | {'bool': 3455} |
| `otherPssKb` | {'int': 3455} |
| `processes` | {'int': 3455} |
| `pssFallbackProcesses` | {'int': 3455} |
| `pssShmemKb` | {'int': 3455} |
| `shmemKb` | {'int': 3455} |
| `systemdProcesses` | {'int': 3455} |
| `systemdPssKb` | {'int': 3455} |
| `tmpfsDevShmKb` | {'int': 3455} |
| `tmpfsOtherKb` | {'int': 3455} |
| `tmpfsRunKb` | {'int': 3455} |
| `tmpfsRunUserKb` | {'int': 3455} |
| `tmpfsTailnetKb` | {'int': 3455} |
| `tmpfsTotalUsedKb` | {'int': 3455} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3455} |
| `boundedLogPssKb` | {'int': 3455} |
| `boxNodeOtherPssKb` | {'int': 3455} |
| `boxSystemPssKb` | {'int': 3455} |
| `cookiePersistPssKb` | {'int': 3455} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3455} |
| `desktopOtherPssKb` | {'int': 3455} |
| `egressTunnelPssKb` | {'int': 3455} |
| `execDaemonPrimaryPssKb` | {'int': 3455} |
| `execDaemonWindowProcesses` | {'int': 3455} |
| `execDaemonWindowPssKb` | {'int': 3455} |
| `exitWatchPssKb` | {'int': 3455} |
| `kind` | {'str': 3455} |
| `memoryTuning` | {'bool': 3455} |
| `memoryWatchPssKb` | {'int': 3455} |
| `picomPssKb` | {'int': 3455} |
| `playwrightServerPssKb` | {'int': 3455} |
| `playwrightWorkerPssKb` | {'int': 3455} |
| `sandHostPssKb` | {'int': 3455} |
| `sessionSyncPssKb` | {'int': 3455} |
| `storeFusePssKb` | {'int': 3455} |
| `supervisorPssKb` | {'int': 3455} |
| `systemdJournaldPssKb` | {'int': 3455} |
| `systemdOtherPssKb` | {'int': 3455} |
| `trustAnchorsPssKb` | {'int': 3455} |
| `uaGovernorPssKb` | {'int': 3455} |
| `unrecognizedNodeProcesses` | {'int': 3455} |
| `unrecognizedNodePssKb` | {'int': 3455} |
| `unrecognizedOtherPssKb` | {'int': 3455} |
| `webBotAuthPssKb` | {'int': 3455} |
| `websockifyPssKb` | {'int': 3455} |
| `windowRouterPssKb` | {'int': 3455} |
| `x11vncPssKb` | {'int': 3455} |
| `xfcePanelPssKb` | {'int': 3455} |
| `xfwm4PssKb` | {'int': 3455} |
| `xvfbPssKb` | {'int': 3455} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 717} |
| `kind` | {'str': 717} |
| `source` | {'str': 717} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3455 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
