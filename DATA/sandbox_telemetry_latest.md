# sandbox_telemetry_parse — 2026-12-31 19:29:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5087023 lines=7254
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3282 |
| `process_role_sample` | 3282 |
| `store_fuse_start` | 678 |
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
| `chromeBrowserPssKb` | {'int': 3282} |
| `chromeGpuPssKb` | {'int': 3282} |
| `chromeOtherPssKb` | {'int': 3282} |
| `chromeProcesses` | {'int': 3282} |
| `chromeProfiles` | {'int': 3282} |
| `chromeRendererMaxPssKb` | {'int': 3282} |
| `chromeRendererPssKb` | {'int': 3282} |
| `chromeRenderers` | {'int': 3282} |
| `chromeTabs` | {'int': 3282} |
| `chromeTabsProbedProfiles` | {'int': 3282} |
| `chromeUtilityPssKb` | {'int': 3282} |
| `desktopPssKb` | {'int': 3282} |
| `hostPssKb` | {'int': 3282} |
| `initMode` | {'str': 3282} |
| `kind` | {'str': 3282} |
| `memAvailableKb` | {'int': 3282} |
| `memTotalKb` | {'int': 3282} |
| `memoryTuning` | {'bool': 3282} |
| `otherPssKb` | {'int': 3282} |
| `processes` | {'int': 3282} |
| `pssFallbackProcesses` | {'int': 3282} |
| `pssShmemKb` | {'int': 3282} |
| `shmemKb` | {'int': 3282} |
| `systemdProcesses` | {'int': 3282} |
| `systemdPssKb` | {'int': 3282} |
| `tmpfsDevShmKb` | {'int': 3282} |
| `tmpfsOtherKb` | {'int': 3282} |
| `tmpfsRunKb` | {'int': 3282} |
| `tmpfsRunUserKb` | {'int': 3282} |
| `tmpfsTailnetKb` | {'int': 3282} |
| `tmpfsTotalUsedKb` | {'int': 3282} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3282} |
| `boundedLogPssKb` | {'int': 3282} |
| `boxNodeOtherPssKb` | {'int': 3282} |
| `boxSystemPssKb` | {'int': 3282} |
| `cookiePersistPssKb` | {'int': 3282} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3282} |
| `desktopOtherPssKb` | {'int': 3282} |
| `egressTunnelPssKb` | {'int': 3282} |
| `execDaemonPrimaryPssKb` | {'int': 3282} |
| `execDaemonWindowProcesses` | {'int': 3282} |
| `execDaemonWindowPssKb` | {'int': 3282} |
| `exitWatchPssKb` | {'int': 3282} |
| `kind` | {'str': 3282} |
| `memoryTuning` | {'bool': 3282} |
| `memoryWatchPssKb` | {'int': 3282} |
| `picomPssKb` | {'int': 3282} |
| `playwrightServerPssKb` | {'int': 3282} |
| `playwrightWorkerPssKb` | {'int': 3282} |
| `sandHostPssKb` | {'int': 3282} |
| `sessionSyncPssKb` | {'int': 3282} |
| `storeFusePssKb` | {'int': 3282} |
| `supervisorPssKb` | {'int': 3282} |
| `systemdJournaldPssKb` | {'int': 3282} |
| `systemdOtherPssKb` | {'int': 3282} |
| `trustAnchorsPssKb` | {'int': 3282} |
| `uaGovernorPssKb` | {'int': 3282} |
| `unrecognizedNodeProcesses` | {'int': 3282} |
| `unrecognizedNodePssKb` | {'int': 3282} |
| `unrecognizedOtherPssKb` | {'int': 3282} |
| `webBotAuthPssKb` | {'int': 3282} |
| `websockifyPssKb` | {'int': 3282} |
| `windowRouterPssKb` | {'int': 3282} |
| `x11vncPssKb` | {'int': 3282} |
| `xfcePanelPssKb` | {'int': 3282} |
| `xfwm4PssKb` | {'int': 3282} |
| `xvfbPssKb` | {'int': 3282} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 678} |
| `kind` | {'str': 678} |
| `source` | {'str': 678} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3282 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
