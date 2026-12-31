# sandbox_telemetry_parse — 2026-12-31 16:26:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4909545 lines=6992
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3168 |
| `process_role_sample` | 3168 |
| `store_fuse_start` | 644 |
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
| `chromeBrowserPssKb` | {'int': 3168} |
| `chromeGpuPssKb` | {'int': 3168} |
| `chromeOtherPssKb` | {'int': 3168} |
| `chromeProcesses` | {'int': 3168} |
| `chromeProfiles` | {'int': 3168} |
| `chromeRendererMaxPssKb` | {'int': 3168} |
| `chromeRendererPssKb` | {'int': 3168} |
| `chromeRenderers` | {'int': 3168} |
| `chromeTabs` | {'int': 3168} |
| `chromeTabsProbedProfiles` | {'int': 3168} |
| `chromeUtilityPssKb` | {'int': 3168} |
| `desktopPssKb` | {'int': 3168} |
| `hostPssKb` | {'int': 3168} |
| `initMode` | {'str': 3168} |
| `kind` | {'str': 3168} |
| `memAvailableKb` | {'int': 3168} |
| `memTotalKb` | {'int': 3168} |
| `memoryTuning` | {'bool': 3168} |
| `otherPssKb` | {'int': 3168} |
| `processes` | {'int': 3168} |
| `pssFallbackProcesses` | {'int': 3168} |
| `pssShmemKb` | {'int': 3168} |
| `shmemKb` | {'int': 3168} |
| `systemdProcesses` | {'int': 3168} |
| `systemdPssKb` | {'int': 3168} |
| `tmpfsDevShmKb` | {'int': 3168} |
| `tmpfsOtherKb` | {'int': 3168} |
| `tmpfsRunKb` | {'int': 3168} |
| `tmpfsRunUserKb` | {'int': 3168} |
| `tmpfsTailnetKb` | {'int': 3168} |
| `tmpfsTotalUsedKb` | {'int': 3168} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3168} |
| `boundedLogPssKb` | {'int': 3168} |
| `boxNodeOtherPssKb` | {'int': 3168} |
| `boxSystemPssKb` | {'int': 3168} |
| `cookiePersistPssKb` | {'int': 3168} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3168} |
| `desktopOtherPssKb` | {'int': 3168} |
| `egressTunnelPssKb` | {'int': 3168} |
| `execDaemonPrimaryPssKb` | {'int': 3168} |
| `execDaemonWindowProcesses` | {'int': 3168} |
| `execDaemonWindowPssKb` | {'int': 3168} |
| `exitWatchPssKb` | {'int': 3168} |
| `kind` | {'str': 3168} |
| `memoryTuning` | {'bool': 3168} |
| `memoryWatchPssKb` | {'int': 3168} |
| `picomPssKb` | {'int': 3168} |
| `playwrightServerPssKb` | {'int': 3168} |
| `playwrightWorkerPssKb` | {'int': 3168} |
| `sandHostPssKb` | {'int': 3168} |
| `sessionSyncPssKb` | {'int': 3168} |
| `storeFusePssKb` | {'int': 3168} |
| `supervisorPssKb` | {'int': 3168} |
| `systemdJournaldPssKb` | {'int': 3168} |
| `systemdOtherPssKb` | {'int': 3168} |
| `trustAnchorsPssKb` | {'int': 3168} |
| `uaGovernorPssKb` | {'int': 3168} |
| `unrecognizedNodeProcesses` | {'int': 3168} |
| `unrecognizedNodePssKb` | {'int': 3168} |
| `unrecognizedOtherPssKb` | {'int': 3168} |
| `webBotAuthPssKb` | {'int': 3168} |
| `websockifyPssKb` | {'int': 3168} |
| `windowRouterPssKb` | {'int': 3168} |
| `x11vncPssKb` | {'int': 3168} |
| `xfcePanelPssKb` | {'int': 3168} |
| `xfwm4PssKb` | {'int': 3168} |
| `xvfbPssKb` | {'int': 3168} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 644} |
| `kind` | {'str': 644} |
| `source` | {'str': 644} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3168 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
