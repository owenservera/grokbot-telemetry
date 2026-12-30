# sandbox_telemetry_parse — 2026-12-30 01:39:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2365711 lines=3361
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1527 |
| `process_role_sample` | 1527 |
| `store_fuse_start` | 299 |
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
| `chromeBrowserPssKb` | {'int': 1527} |
| `chromeGpuPssKb` | {'int': 1527} |
| `chromeOtherPssKb` | {'int': 1527} |
| `chromeProcesses` | {'int': 1527} |
| `chromeProfiles` | {'int': 1527} |
| `chromeRendererMaxPssKb` | {'int': 1527} |
| `chromeRendererPssKb` | {'int': 1527} |
| `chromeRenderers` | {'int': 1527} |
| `chromeTabs` | {'int': 1527} |
| `chromeTabsProbedProfiles` | {'int': 1527} |
| `chromeUtilityPssKb` | {'int': 1527} |
| `desktopPssKb` | {'int': 1527} |
| `hostPssKb` | {'int': 1527} |
| `initMode` | {'str': 1527} |
| `kind` | {'str': 1527} |
| `memAvailableKb` | {'int': 1527} |
| `memTotalKb` | {'int': 1527} |
| `memoryTuning` | {'bool': 1527} |
| `otherPssKb` | {'int': 1527} |
| `processes` | {'int': 1527} |
| `pssFallbackProcesses` | {'int': 1527} |
| `pssShmemKb` | {'int': 1527} |
| `shmemKb` | {'int': 1527} |
| `systemdProcesses` | {'int': 1527} |
| `systemdPssKb` | {'int': 1527} |
| `tmpfsDevShmKb` | {'int': 1527} |
| `tmpfsOtherKb` | {'int': 1527} |
| `tmpfsRunKb` | {'int': 1527} |
| `tmpfsRunUserKb` | {'int': 1527} |
| `tmpfsTailnetKb` | {'int': 1527} |
| `tmpfsTotalUsedKb` | {'int': 1527} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1527} |
| `boundedLogPssKb` | {'int': 1527} |
| `boxNodeOtherPssKb` | {'int': 1527} |
| `boxSystemPssKb` | {'int': 1527} |
| `cookiePersistPssKb` | {'int': 1527} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1527} |
| `desktopOtherPssKb` | {'int': 1527} |
| `egressTunnelPssKb` | {'int': 1527} |
| `execDaemonPrimaryPssKb` | {'int': 1527} |
| `execDaemonWindowProcesses` | {'int': 1527} |
| `execDaemonWindowPssKb` | {'int': 1527} |
| `exitWatchPssKb` | {'int': 1527} |
| `kind` | {'str': 1527} |
| `memoryTuning` | {'bool': 1527} |
| `memoryWatchPssKb` | {'int': 1527} |
| `picomPssKb` | {'int': 1527} |
| `playwrightServerPssKb` | {'int': 1527} |
| `playwrightWorkerPssKb` | {'int': 1527} |
| `sandHostPssKb` | {'int': 1527} |
| `sessionSyncPssKb` | {'int': 1527} |
| `storeFusePssKb` | {'int': 1527} |
| `supervisorPssKb` | {'int': 1527} |
| `systemdJournaldPssKb` | {'int': 1527} |
| `systemdOtherPssKb` | {'int': 1527} |
| `trustAnchorsPssKb` | {'int': 1527} |
| `uaGovernorPssKb` | {'int': 1527} |
| `unrecognizedNodeProcesses` | {'int': 1527} |
| `unrecognizedNodePssKb` | {'int': 1527} |
| `unrecognizedOtherPssKb` | {'int': 1527} |
| `webBotAuthPssKb` | {'int': 1527} |
| `websockifyPssKb` | {'int': 1527} |
| `windowRouterPssKb` | {'int': 1527} |
| `x11vncPssKb` | {'int': 1527} |
| `xfcePanelPssKb` | {'int': 1527} |
| `xfwm4PssKb` | {'int': 1527} |
| `xvfbPssKb` | {'int': 1527} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 299} |
| `kind` | {'str': 299} |
| `source` | {'str': 299} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1527 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
