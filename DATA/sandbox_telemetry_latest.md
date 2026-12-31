# sandbox_telemetry_parse — 2026-12-31 13:14:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4703086 lines=6693
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3035 |
| `process_role_sample` | 3035 |
| `store_fuse_start` | 611 |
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
| `chromeBrowserPssKb` | {'int': 3035} |
| `chromeGpuPssKb` | {'int': 3035} |
| `chromeOtherPssKb` | {'int': 3035} |
| `chromeProcesses` | {'int': 3035} |
| `chromeProfiles` | {'int': 3035} |
| `chromeRendererMaxPssKb` | {'int': 3035} |
| `chromeRendererPssKb` | {'int': 3035} |
| `chromeRenderers` | {'int': 3035} |
| `chromeTabs` | {'int': 3035} |
| `chromeTabsProbedProfiles` | {'int': 3035} |
| `chromeUtilityPssKb` | {'int': 3035} |
| `desktopPssKb` | {'int': 3035} |
| `hostPssKb` | {'int': 3035} |
| `initMode` | {'str': 3035} |
| `kind` | {'str': 3035} |
| `memAvailableKb` | {'int': 3035} |
| `memTotalKb` | {'int': 3035} |
| `memoryTuning` | {'bool': 3035} |
| `otherPssKb` | {'int': 3035} |
| `processes` | {'int': 3035} |
| `pssFallbackProcesses` | {'int': 3035} |
| `pssShmemKb` | {'int': 3035} |
| `shmemKb` | {'int': 3035} |
| `systemdProcesses` | {'int': 3035} |
| `systemdPssKb` | {'int': 3035} |
| `tmpfsDevShmKb` | {'int': 3035} |
| `tmpfsOtherKb` | {'int': 3035} |
| `tmpfsRunKb` | {'int': 3035} |
| `tmpfsRunUserKb` | {'int': 3035} |
| `tmpfsTailnetKb` | {'int': 3035} |
| `tmpfsTotalUsedKb` | {'int': 3035} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3035} |
| `boundedLogPssKb` | {'int': 3035} |
| `boxNodeOtherPssKb` | {'int': 3035} |
| `boxSystemPssKb` | {'int': 3035} |
| `cookiePersistPssKb` | {'int': 3035} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3035} |
| `desktopOtherPssKb` | {'int': 3035} |
| `egressTunnelPssKb` | {'int': 3035} |
| `execDaemonPrimaryPssKb` | {'int': 3035} |
| `execDaemonWindowProcesses` | {'int': 3035} |
| `execDaemonWindowPssKb` | {'int': 3035} |
| `exitWatchPssKb` | {'int': 3035} |
| `kind` | {'str': 3035} |
| `memoryTuning` | {'bool': 3035} |
| `memoryWatchPssKb` | {'int': 3035} |
| `picomPssKb` | {'int': 3035} |
| `playwrightServerPssKb` | {'int': 3035} |
| `playwrightWorkerPssKb` | {'int': 3035} |
| `sandHostPssKb` | {'int': 3035} |
| `sessionSyncPssKb` | {'int': 3035} |
| `storeFusePssKb` | {'int': 3035} |
| `supervisorPssKb` | {'int': 3035} |
| `systemdJournaldPssKb` | {'int': 3035} |
| `systemdOtherPssKb` | {'int': 3035} |
| `trustAnchorsPssKb` | {'int': 3035} |
| `uaGovernorPssKb` | {'int': 3035} |
| `unrecognizedNodeProcesses` | {'int': 3035} |
| `unrecognizedNodePssKb` | {'int': 3035} |
| `unrecognizedOtherPssKb` | {'int': 3035} |
| `webBotAuthPssKb` | {'int': 3035} |
| `websockifyPssKb` | {'int': 3035} |
| `windowRouterPssKb` | {'int': 3035} |
| `x11vncPssKb` | {'int': 3035} |
| `xfcePanelPssKb` | {'int': 3035} |
| `xfwm4PssKb` | {'int': 3035} |
| `xvfbPssKb` | {'int': 3035} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 611} |
| `kind` | {'str': 611} |
| `source` | {'str': 611} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3035 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
