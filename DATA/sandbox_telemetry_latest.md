# sandbox_telemetry_parse — 2026-12-29 01:48:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=784711 lines=1121
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 506 |
| `process_role_sample` | 506 |
| `store_fuse_start` | 101 |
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
| `chromeBrowserPssKb` | {'int': 506} |
| `chromeGpuPssKb` | {'int': 506} |
| `chromeOtherPssKb` | {'int': 506} |
| `chromeProcesses` | {'int': 506} |
| `chromeProfiles` | {'int': 506} |
| `chromeRendererMaxPssKb` | {'int': 506} |
| `chromeRendererPssKb` | {'int': 506} |
| `chromeRenderers` | {'int': 506} |
| `chromeTabs` | {'int': 506} |
| `chromeTabsProbedProfiles` | {'int': 506} |
| `chromeUtilityPssKb` | {'int': 506} |
| `desktopPssKb` | {'int': 506} |
| `hostPssKb` | {'int': 506} |
| `initMode` | {'str': 506} |
| `kind` | {'str': 506} |
| `memAvailableKb` | {'int': 506} |
| `memTotalKb` | {'int': 506} |
| `memoryTuning` | {'bool': 506} |
| `otherPssKb` | {'int': 506} |
| `processes` | {'int': 506} |
| `pssFallbackProcesses` | {'int': 506} |
| `pssShmemKb` | {'int': 506} |
| `shmemKb` | {'int': 506} |
| `systemdProcesses` | {'int': 506} |
| `systemdPssKb` | {'int': 506} |
| `tmpfsDevShmKb` | {'int': 506} |
| `tmpfsOtherKb` | {'int': 506} |
| `tmpfsRunKb` | {'int': 506} |
| `tmpfsRunUserKb` | {'int': 506} |
| `tmpfsTailnetKb` | {'int': 506} |
| `tmpfsTotalUsedKb` | {'int': 506} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 506} |
| `boundedLogPssKb` | {'int': 506} |
| `boxNodeOtherPssKb` | {'int': 506} |
| `boxSystemPssKb` | {'int': 506} |
| `cookiePersistPssKb` | {'int': 506} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 506} |
| `desktopOtherPssKb` | {'int': 506} |
| `egressTunnelPssKb` | {'int': 506} |
| `execDaemonPrimaryPssKb` | {'int': 506} |
| `execDaemonWindowProcesses` | {'int': 506} |
| `execDaemonWindowPssKb` | {'int': 506} |
| `exitWatchPssKb` | {'int': 506} |
| `kind` | {'str': 506} |
| `memoryTuning` | {'bool': 506} |
| `memoryWatchPssKb` | {'int': 506} |
| `picomPssKb` | {'int': 506} |
| `playwrightServerPssKb` | {'int': 506} |
| `playwrightWorkerPssKb` | {'int': 506} |
| `sandHostPssKb` | {'int': 506} |
| `sessionSyncPssKb` | {'int': 506} |
| `storeFusePssKb` | {'int': 506} |
| `supervisorPssKb` | {'int': 506} |
| `systemdJournaldPssKb` | {'int': 506} |
| `systemdOtherPssKb` | {'int': 506} |
| `trustAnchorsPssKb` | {'int': 506} |
| `uaGovernorPssKb` | {'int': 506} |
| `unrecognizedNodeProcesses` | {'int': 506} |
| `unrecognizedNodePssKb` | {'int': 506} |
| `unrecognizedOtherPssKb` | {'int': 506} |
| `webBotAuthPssKb` | {'int': 506} |
| `websockifyPssKb` | {'int': 506} |
| `windowRouterPssKb` | {'int': 506} |
| `x11vncPssKb` | {'int': 506} |
| `xfcePanelPssKb` | {'int': 506} |
| `xfwm4PssKb` | {'int': 506} |
| `xvfbPssKb` | {'int': 506} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 101} |
| `kind` | {'str': 101} |
| `source` | {'str': 101} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=506 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
