# sandbox_telemetry_parse — 2026-12-31 05:33:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4200934 lines=5978
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2711 |
| `process_role_sample` | 2711 |
| `store_fuse_start` | 544 |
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
| `chromeBrowserPssKb` | {'int': 2711} |
| `chromeGpuPssKb` | {'int': 2711} |
| `chromeOtherPssKb` | {'int': 2711} |
| `chromeProcesses` | {'int': 2711} |
| `chromeProfiles` | {'int': 2711} |
| `chromeRendererMaxPssKb` | {'int': 2711} |
| `chromeRendererPssKb` | {'int': 2711} |
| `chromeRenderers` | {'int': 2711} |
| `chromeTabs` | {'int': 2711} |
| `chromeTabsProbedProfiles` | {'int': 2711} |
| `chromeUtilityPssKb` | {'int': 2711} |
| `desktopPssKb` | {'int': 2711} |
| `hostPssKb` | {'int': 2711} |
| `initMode` | {'str': 2711} |
| `kind` | {'str': 2711} |
| `memAvailableKb` | {'int': 2711} |
| `memTotalKb` | {'int': 2711} |
| `memoryTuning` | {'bool': 2711} |
| `otherPssKb` | {'int': 2711} |
| `processes` | {'int': 2711} |
| `pssFallbackProcesses` | {'int': 2711} |
| `pssShmemKb` | {'int': 2711} |
| `shmemKb` | {'int': 2711} |
| `systemdProcesses` | {'int': 2711} |
| `systemdPssKb` | {'int': 2711} |
| `tmpfsDevShmKb` | {'int': 2711} |
| `tmpfsOtherKb` | {'int': 2711} |
| `tmpfsRunKb` | {'int': 2711} |
| `tmpfsRunUserKb` | {'int': 2711} |
| `tmpfsTailnetKb` | {'int': 2711} |
| `tmpfsTotalUsedKb` | {'int': 2711} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2711} |
| `boundedLogPssKb` | {'int': 2711} |
| `boxNodeOtherPssKb` | {'int': 2711} |
| `boxSystemPssKb` | {'int': 2711} |
| `cookiePersistPssKb` | {'int': 2711} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2711} |
| `desktopOtherPssKb` | {'int': 2711} |
| `egressTunnelPssKb` | {'int': 2711} |
| `execDaemonPrimaryPssKb` | {'int': 2711} |
| `execDaemonWindowProcesses` | {'int': 2711} |
| `execDaemonWindowPssKb` | {'int': 2711} |
| `exitWatchPssKb` | {'int': 2711} |
| `kind` | {'str': 2711} |
| `memoryTuning` | {'bool': 2711} |
| `memoryWatchPssKb` | {'int': 2711} |
| `picomPssKb` | {'int': 2711} |
| `playwrightServerPssKb` | {'int': 2711} |
| `playwrightWorkerPssKb` | {'int': 2711} |
| `sandHostPssKb` | {'int': 2711} |
| `sessionSyncPssKb` | {'int': 2711} |
| `storeFusePssKb` | {'int': 2711} |
| `supervisorPssKb` | {'int': 2711} |
| `systemdJournaldPssKb` | {'int': 2711} |
| `systemdOtherPssKb` | {'int': 2711} |
| `trustAnchorsPssKb` | {'int': 2711} |
| `uaGovernorPssKb` | {'int': 2711} |
| `unrecognizedNodeProcesses` | {'int': 2711} |
| `unrecognizedNodePssKb` | {'int': 2711} |
| `unrecognizedOtherPssKb` | {'int': 2711} |
| `webBotAuthPssKb` | {'int': 2711} |
| `websockifyPssKb` | {'int': 2711} |
| `windowRouterPssKb` | {'int': 2711} |
| `x11vncPssKb` | {'int': 2711} |
| `xfcePanelPssKb` | {'int': 2711} |
| `xfwm4PssKb` | {'int': 2711} |
| `xvfbPssKb` | {'int': 2711} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 544} |
| `kind` | {'str': 544} |
| `source` | {'str': 544} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2711 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
