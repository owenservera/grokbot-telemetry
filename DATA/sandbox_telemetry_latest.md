# sandbox_telemetry_parse — 2026-12-31 19:15:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5072972 lines=7233
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3273 |
| `process_role_sample` | 3273 |
| `store_fuse_start` | 675 |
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
| `chromeBrowserPssKb` | {'int': 3273} |
| `chromeGpuPssKb` | {'int': 3273} |
| `chromeOtherPssKb` | {'int': 3273} |
| `chromeProcesses` | {'int': 3273} |
| `chromeProfiles` | {'int': 3273} |
| `chromeRendererMaxPssKb` | {'int': 3273} |
| `chromeRendererPssKb` | {'int': 3273} |
| `chromeRenderers` | {'int': 3273} |
| `chromeTabs` | {'int': 3273} |
| `chromeTabsProbedProfiles` | {'int': 3273} |
| `chromeUtilityPssKb` | {'int': 3273} |
| `desktopPssKb` | {'int': 3273} |
| `hostPssKb` | {'int': 3273} |
| `initMode` | {'str': 3273} |
| `kind` | {'str': 3273} |
| `memAvailableKb` | {'int': 3273} |
| `memTotalKb` | {'int': 3273} |
| `memoryTuning` | {'bool': 3273} |
| `otherPssKb` | {'int': 3273} |
| `processes` | {'int': 3273} |
| `pssFallbackProcesses` | {'int': 3273} |
| `pssShmemKb` | {'int': 3273} |
| `shmemKb` | {'int': 3273} |
| `systemdProcesses` | {'int': 3273} |
| `systemdPssKb` | {'int': 3273} |
| `tmpfsDevShmKb` | {'int': 3273} |
| `tmpfsOtherKb` | {'int': 3273} |
| `tmpfsRunKb` | {'int': 3273} |
| `tmpfsRunUserKb` | {'int': 3273} |
| `tmpfsTailnetKb` | {'int': 3273} |
| `tmpfsTotalUsedKb` | {'int': 3273} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3273} |
| `boundedLogPssKb` | {'int': 3273} |
| `boxNodeOtherPssKb` | {'int': 3273} |
| `boxSystemPssKb` | {'int': 3273} |
| `cookiePersistPssKb` | {'int': 3273} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3273} |
| `desktopOtherPssKb` | {'int': 3273} |
| `egressTunnelPssKb` | {'int': 3273} |
| `execDaemonPrimaryPssKb` | {'int': 3273} |
| `execDaemonWindowProcesses` | {'int': 3273} |
| `execDaemonWindowPssKb` | {'int': 3273} |
| `exitWatchPssKb` | {'int': 3273} |
| `kind` | {'str': 3273} |
| `memoryTuning` | {'bool': 3273} |
| `memoryWatchPssKb` | {'int': 3273} |
| `picomPssKb` | {'int': 3273} |
| `playwrightServerPssKb` | {'int': 3273} |
| `playwrightWorkerPssKb` | {'int': 3273} |
| `sandHostPssKb` | {'int': 3273} |
| `sessionSyncPssKb` | {'int': 3273} |
| `storeFusePssKb` | {'int': 3273} |
| `supervisorPssKb` | {'int': 3273} |
| `systemdJournaldPssKb` | {'int': 3273} |
| `systemdOtherPssKb` | {'int': 3273} |
| `trustAnchorsPssKb` | {'int': 3273} |
| `uaGovernorPssKb` | {'int': 3273} |
| `unrecognizedNodeProcesses` | {'int': 3273} |
| `unrecognizedNodePssKb` | {'int': 3273} |
| `unrecognizedOtherPssKb` | {'int': 3273} |
| `webBotAuthPssKb` | {'int': 3273} |
| `websockifyPssKb` | {'int': 3273} |
| `windowRouterPssKb` | {'int': 3273} |
| `x11vncPssKb` | {'int': 3273} |
| `xfcePanelPssKb` | {'int': 3273} |
| `xfwm4PssKb` | {'int': 3273} |
| `xvfbPssKb` | {'int': 3273} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 675} |
| `kind` | {'str': 675} |
| `source` | {'str': 675} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3273 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
