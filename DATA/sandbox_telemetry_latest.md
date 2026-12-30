# sandbox_telemetry_parse — 2026-12-30 16:14:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3337020 lines=4739
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2154 |
| `process_role_sample` | 2154 |
| `store_fuse_start` | 423 |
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
| `chromeBrowserPssKb` | {'int': 2154} |
| `chromeGpuPssKb` | {'int': 2154} |
| `chromeOtherPssKb` | {'int': 2154} |
| `chromeProcesses` | {'int': 2154} |
| `chromeProfiles` | {'int': 2154} |
| `chromeRendererMaxPssKb` | {'int': 2154} |
| `chromeRendererPssKb` | {'int': 2154} |
| `chromeRenderers` | {'int': 2154} |
| `chromeTabs` | {'int': 2154} |
| `chromeTabsProbedProfiles` | {'int': 2154} |
| `chromeUtilityPssKb` | {'int': 2154} |
| `desktopPssKb` | {'int': 2154} |
| `hostPssKb` | {'int': 2154} |
| `initMode` | {'str': 2154} |
| `kind` | {'str': 2154} |
| `memAvailableKb` | {'int': 2154} |
| `memTotalKb` | {'int': 2154} |
| `memoryTuning` | {'bool': 2154} |
| `otherPssKb` | {'int': 2154} |
| `processes` | {'int': 2154} |
| `pssFallbackProcesses` | {'int': 2154} |
| `pssShmemKb` | {'int': 2154} |
| `shmemKb` | {'int': 2154} |
| `systemdProcesses` | {'int': 2154} |
| `systemdPssKb` | {'int': 2154} |
| `tmpfsDevShmKb` | {'int': 2154} |
| `tmpfsOtherKb` | {'int': 2154} |
| `tmpfsRunKb` | {'int': 2154} |
| `tmpfsRunUserKb` | {'int': 2154} |
| `tmpfsTailnetKb` | {'int': 2154} |
| `tmpfsTotalUsedKb` | {'int': 2154} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2154} |
| `boundedLogPssKb` | {'int': 2154} |
| `boxNodeOtherPssKb` | {'int': 2154} |
| `boxSystemPssKb` | {'int': 2154} |
| `cookiePersistPssKb` | {'int': 2154} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2154} |
| `desktopOtherPssKb` | {'int': 2154} |
| `egressTunnelPssKb` | {'int': 2154} |
| `execDaemonPrimaryPssKb` | {'int': 2154} |
| `execDaemonWindowProcesses` | {'int': 2154} |
| `execDaemonWindowPssKb` | {'int': 2154} |
| `exitWatchPssKb` | {'int': 2154} |
| `kind` | {'str': 2154} |
| `memoryTuning` | {'bool': 2154} |
| `memoryWatchPssKb` | {'int': 2154} |
| `picomPssKb` | {'int': 2154} |
| `playwrightServerPssKb` | {'int': 2154} |
| `playwrightWorkerPssKb` | {'int': 2154} |
| `sandHostPssKb` | {'int': 2154} |
| `sessionSyncPssKb` | {'int': 2154} |
| `storeFusePssKb` | {'int': 2154} |
| `supervisorPssKb` | {'int': 2154} |
| `systemdJournaldPssKb` | {'int': 2154} |
| `systemdOtherPssKb` | {'int': 2154} |
| `trustAnchorsPssKb` | {'int': 2154} |
| `uaGovernorPssKb` | {'int': 2154} |
| `unrecognizedNodeProcesses` | {'int': 2154} |
| `unrecognizedNodePssKb` | {'int': 2154} |
| `unrecognizedOtherPssKb` | {'int': 2154} |
| `webBotAuthPssKb` | {'int': 2154} |
| `websockifyPssKb` | {'int': 2154} |
| `windowRouterPssKb` | {'int': 2154} |
| `x11vncPssKb` | {'int': 2154} |
| `xfcePanelPssKb` | {'int': 2154} |
| `xfwm4PssKb` | {'int': 2154} |
| `xvfbPssKb` | {'int': 2154} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 423} |
| `kind` | {'str': 423} |
| `source` | {'str': 423} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2154 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
