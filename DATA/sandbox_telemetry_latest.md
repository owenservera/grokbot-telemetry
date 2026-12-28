# sandbox_telemetry_parse — 2026-12-28 20:31:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=417582 lines=603
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 269 |
| `process_role_sample` | 269 |
| `store_fuse_start` | 57 |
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
| `chromeBrowserPssKb` | {'int': 269} |
| `chromeGpuPssKb` | {'int': 269} |
| `chromeOtherPssKb` | {'int': 269} |
| `chromeProcesses` | {'int': 269} |
| `chromeProfiles` | {'int': 269} |
| `chromeRendererMaxPssKb` | {'int': 269} |
| `chromeRendererPssKb` | {'int': 269} |
| `chromeRenderers` | {'int': 269} |
| `chromeTabs` | {'int': 269} |
| `chromeTabsProbedProfiles` | {'int': 269} |
| `chromeUtilityPssKb` | {'int': 269} |
| `desktopPssKb` | {'int': 269} |
| `hostPssKb` | {'int': 269} |
| `initMode` | {'str': 269} |
| `kind` | {'str': 269} |
| `memAvailableKb` | {'int': 269} |
| `memTotalKb` | {'int': 269} |
| `memoryTuning` | {'bool': 269} |
| `otherPssKb` | {'int': 269} |
| `processes` | {'int': 269} |
| `pssFallbackProcesses` | {'int': 269} |
| `pssShmemKb` | {'int': 269} |
| `shmemKb` | {'int': 269} |
| `systemdProcesses` | {'int': 269} |
| `systemdPssKb` | {'int': 269} |
| `tmpfsDevShmKb` | {'int': 269} |
| `tmpfsOtherKb` | {'int': 269} |
| `tmpfsRunKb` | {'int': 269} |
| `tmpfsRunUserKb` | {'int': 269} |
| `tmpfsTailnetKb` | {'int': 269} |
| `tmpfsTotalUsedKb` | {'int': 269} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 269} |
| `boundedLogPssKb` | {'int': 269} |
| `boxNodeOtherPssKb` | {'int': 269} |
| `boxSystemPssKb` | {'int': 269} |
| `cookiePersistPssKb` | {'int': 269} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 269} |
| `desktopOtherPssKb` | {'int': 269} |
| `egressTunnelPssKb` | {'int': 269} |
| `execDaemonPrimaryPssKb` | {'int': 269} |
| `execDaemonWindowProcesses` | {'int': 269} |
| `execDaemonWindowPssKb` | {'int': 269} |
| `exitWatchPssKb` | {'int': 269} |
| `kind` | {'str': 269} |
| `memoryTuning` | {'bool': 269} |
| `memoryWatchPssKb` | {'int': 269} |
| `picomPssKb` | {'int': 269} |
| `playwrightServerPssKb` | {'int': 269} |
| `playwrightWorkerPssKb` | {'int': 269} |
| `sandHostPssKb` | {'int': 269} |
| `sessionSyncPssKb` | {'int': 269} |
| `storeFusePssKb` | {'int': 269} |
| `supervisorPssKb` | {'int': 269} |
| `systemdJournaldPssKb` | {'int': 269} |
| `systemdOtherPssKb` | {'int': 269} |
| `trustAnchorsPssKb` | {'int': 269} |
| `uaGovernorPssKb` | {'int': 269} |
| `unrecognizedNodeProcesses` | {'int': 269} |
| `unrecognizedNodePssKb` | {'int': 269} |
| `unrecognizedOtherPssKb` | {'int': 269} |
| `webBotAuthPssKb` | {'int': 269} |
| `websockifyPssKb` | {'int': 269} |
| `windowRouterPssKb` | {'int': 269} |
| `x11vncPssKb` | {'int': 269} |
| `xfcePanelPssKb` | {'int': 269} |
| `xfwm4PssKb` | {'int': 269} |
| `xvfbPssKb` | {'int': 269} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 57} |
| `kind` | {'str': 57} |
| `source` | {'str': 57} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=269 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
