# sandbox_telemetry_parse — 2026-12-31 00:54:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3906031 lines=5552
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2521 |
| `process_role_sample` | 2521 |
| `store_fuse_start` | 498 |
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
| `chromeBrowserPssKb` | {'int': 2521} |
| `chromeGpuPssKb` | {'int': 2521} |
| `chromeOtherPssKb` | {'int': 2521} |
| `chromeProcesses` | {'int': 2521} |
| `chromeProfiles` | {'int': 2521} |
| `chromeRendererMaxPssKb` | {'int': 2521} |
| `chromeRendererPssKb` | {'int': 2521} |
| `chromeRenderers` | {'int': 2521} |
| `chromeTabs` | {'int': 2521} |
| `chromeTabsProbedProfiles` | {'int': 2521} |
| `chromeUtilityPssKb` | {'int': 2521} |
| `desktopPssKb` | {'int': 2521} |
| `hostPssKb` | {'int': 2521} |
| `initMode` | {'str': 2521} |
| `kind` | {'str': 2521} |
| `memAvailableKb` | {'int': 2521} |
| `memTotalKb` | {'int': 2521} |
| `memoryTuning` | {'bool': 2521} |
| `otherPssKb` | {'int': 2521} |
| `processes` | {'int': 2521} |
| `pssFallbackProcesses` | {'int': 2521} |
| `pssShmemKb` | {'int': 2521} |
| `shmemKb` | {'int': 2521} |
| `systemdProcesses` | {'int': 2521} |
| `systemdPssKb` | {'int': 2521} |
| `tmpfsDevShmKb` | {'int': 2521} |
| `tmpfsOtherKb` | {'int': 2521} |
| `tmpfsRunKb` | {'int': 2521} |
| `tmpfsRunUserKb` | {'int': 2521} |
| `tmpfsTailnetKb` | {'int': 2521} |
| `tmpfsTotalUsedKb` | {'int': 2521} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2521} |
| `boundedLogPssKb` | {'int': 2521} |
| `boxNodeOtherPssKb` | {'int': 2521} |
| `boxSystemPssKb` | {'int': 2521} |
| `cookiePersistPssKb` | {'int': 2521} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2521} |
| `desktopOtherPssKb` | {'int': 2521} |
| `egressTunnelPssKb` | {'int': 2521} |
| `execDaemonPrimaryPssKb` | {'int': 2521} |
| `execDaemonWindowProcesses` | {'int': 2521} |
| `execDaemonWindowPssKb` | {'int': 2521} |
| `exitWatchPssKb` | {'int': 2521} |
| `kind` | {'str': 2521} |
| `memoryTuning` | {'bool': 2521} |
| `memoryWatchPssKb` | {'int': 2521} |
| `picomPssKb` | {'int': 2521} |
| `playwrightServerPssKb` | {'int': 2521} |
| `playwrightWorkerPssKb` | {'int': 2521} |
| `sandHostPssKb` | {'int': 2521} |
| `sessionSyncPssKb` | {'int': 2521} |
| `storeFusePssKb` | {'int': 2521} |
| `supervisorPssKb` | {'int': 2521} |
| `systemdJournaldPssKb` | {'int': 2521} |
| `systemdOtherPssKb` | {'int': 2521} |
| `trustAnchorsPssKb` | {'int': 2521} |
| `uaGovernorPssKb` | {'int': 2521} |
| `unrecognizedNodeProcesses` | {'int': 2521} |
| `unrecognizedNodePssKb` | {'int': 2521} |
| `unrecognizedOtherPssKb` | {'int': 2521} |
| `webBotAuthPssKb` | {'int': 2521} |
| `websockifyPssKb` | {'int': 2521} |
| `windowRouterPssKb` | {'int': 2521} |
| `x11vncPssKb` | {'int': 2521} |
| `xfcePanelPssKb` | {'int': 2521} |
| `xfwm4PssKb` | {'int': 2521} |
| `xvfbPssKb` | {'int': 2521} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 498} |
| `kind` | {'str': 498} |
| `source` | {'str': 498} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2521 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
