# sandbox_telemetry_parse — 2026-12-30 04:44:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2562705 lines=3643
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1654 |
| `process_role_sample` | 1654 |
| `store_fuse_start` | 327 |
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
| `chromeBrowserPssKb` | {'int': 1654} |
| `chromeGpuPssKb` | {'int': 1654} |
| `chromeOtherPssKb` | {'int': 1654} |
| `chromeProcesses` | {'int': 1654} |
| `chromeProfiles` | {'int': 1654} |
| `chromeRendererMaxPssKb` | {'int': 1654} |
| `chromeRendererPssKb` | {'int': 1654} |
| `chromeRenderers` | {'int': 1654} |
| `chromeTabs` | {'int': 1654} |
| `chromeTabsProbedProfiles` | {'int': 1654} |
| `chromeUtilityPssKb` | {'int': 1654} |
| `desktopPssKb` | {'int': 1654} |
| `hostPssKb` | {'int': 1654} |
| `initMode` | {'str': 1654} |
| `kind` | {'str': 1654} |
| `memAvailableKb` | {'int': 1654} |
| `memTotalKb` | {'int': 1654} |
| `memoryTuning` | {'bool': 1654} |
| `otherPssKb` | {'int': 1654} |
| `processes` | {'int': 1654} |
| `pssFallbackProcesses` | {'int': 1654} |
| `pssShmemKb` | {'int': 1654} |
| `shmemKb` | {'int': 1654} |
| `systemdProcesses` | {'int': 1654} |
| `systemdPssKb` | {'int': 1654} |
| `tmpfsDevShmKb` | {'int': 1654} |
| `tmpfsOtherKb` | {'int': 1654} |
| `tmpfsRunKb` | {'int': 1654} |
| `tmpfsRunUserKb` | {'int': 1654} |
| `tmpfsTailnetKb` | {'int': 1654} |
| `tmpfsTotalUsedKb` | {'int': 1654} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1654} |
| `boundedLogPssKb` | {'int': 1654} |
| `boxNodeOtherPssKb` | {'int': 1654} |
| `boxSystemPssKb` | {'int': 1654} |
| `cookiePersistPssKb` | {'int': 1654} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1654} |
| `desktopOtherPssKb` | {'int': 1654} |
| `egressTunnelPssKb` | {'int': 1654} |
| `execDaemonPrimaryPssKb` | {'int': 1654} |
| `execDaemonWindowProcesses` | {'int': 1654} |
| `execDaemonWindowPssKb` | {'int': 1654} |
| `exitWatchPssKb` | {'int': 1654} |
| `kind` | {'str': 1654} |
| `memoryTuning` | {'bool': 1654} |
| `memoryWatchPssKb` | {'int': 1654} |
| `picomPssKb` | {'int': 1654} |
| `playwrightServerPssKb` | {'int': 1654} |
| `playwrightWorkerPssKb` | {'int': 1654} |
| `sandHostPssKb` | {'int': 1654} |
| `sessionSyncPssKb` | {'int': 1654} |
| `storeFusePssKb` | {'int': 1654} |
| `supervisorPssKb` | {'int': 1654} |
| `systemdJournaldPssKb` | {'int': 1654} |
| `systemdOtherPssKb` | {'int': 1654} |
| `trustAnchorsPssKb` | {'int': 1654} |
| `uaGovernorPssKb` | {'int': 1654} |
| `unrecognizedNodeProcesses` | {'int': 1654} |
| `unrecognizedNodePssKb` | {'int': 1654} |
| `unrecognizedOtherPssKb` | {'int': 1654} |
| `webBotAuthPssKb` | {'int': 1654} |
| `websockifyPssKb` | {'int': 1654} |
| `windowRouterPssKb` | {'int': 1654} |
| `x11vncPssKb` | {'int': 1654} |
| `xfcePanelPssKb` | {'int': 1654} |
| `xfwm4PssKb` | {'int': 1654} |
| `xvfbPssKb` | {'int': 1654} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 327} |
| `kind` | {'str': 327} |
| `source` | {'str': 327} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1654 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
