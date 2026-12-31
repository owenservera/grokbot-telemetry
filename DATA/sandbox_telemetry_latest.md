# sandbox_telemetry_parse — 2026-12-31 08:23:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4382181 lines=6235
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2828 |
| `process_role_sample` | 2828 |
| `store_fuse_start` | 567 |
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
| `chromeBrowserPssKb` | {'int': 2828} |
| `chromeGpuPssKb` | {'int': 2828} |
| `chromeOtherPssKb` | {'int': 2828} |
| `chromeProcesses` | {'int': 2828} |
| `chromeProfiles` | {'int': 2828} |
| `chromeRendererMaxPssKb` | {'int': 2828} |
| `chromeRendererPssKb` | {'int': 2828} |
| `chromeRenderers` | {'int': 2828} |
| `chromeTabs` | {'int': 2828} |
| `chromeTabsProbedProfiles` | {'int': 2828} |
| `chromeUtilityPssKb` | {'int': 2828} |
| `desktopPssKb` | {'int': 2828} |
| `hostPssKb` | {'int': 2828} |
| `initMode` | {'str': 2828} |
| `kind` | {'str': 2828} |
| `memAvailableKb` | {'int': 2828} |
| `memTotalKb` | {'int': 2828} |
| `memoryTuning` | {'bool': 2828} |
| `otherPssKb` | {'int': 2828} |
| `processes` | {'int': 2828} |
| `pssFallbackProcesses` | {'int': 2828} |
| `pssShmemKb` | {'int': 2828} |
| `shmemKb` | {'int': 2828} |
| `systemdProcesses` | {'int': 2828} |
| `systemdPssKb` | {'int': 2828} |
| `tmpfsDevShmKb` | {'int': 2828} |
| `tmpfsOtherKb` | {'int': 2828} |
| `tmpfsRunKb` | {'int': 2828} |
| `tmpfsRunUserKb` | {'int': 2828} |
| `tmpfsTailnetKb` | {'int': 2828} |
| `tmpfsTotalUsedKb` | {'int': 2828} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2828} |
| `boundedLogPssKb` | {'int': 2828} |
| `boxNodeOtherPssKb` | {'int': 2828} |
| `boxSystemPssKb` | {'int': 2828} |
| `cookiePersistPssKb` | {'int': 2828} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2828} |
| `desktopOtherPssKb` | {'int': 2828} |
| `egressTunnelPssKb` | {'int': 2828} |
| `execDaemonPrimaryPssKb` | {'int': 2828} |
| `execDaemonWindowProcesses` | {'int': 2828} |
| `execDaemonWindowPssKb` | {'int': 2828} |
| `exitWatchPssKb` | {'int': 2828} |
| `kind` | {'str': 2828} |
| `memoryTuning` | {'bool': 2828} |
| `memoryWatchPssKb` | {'int': 2828} |
| `picomPssKb` | {'int': 2828} |
| `playwrightServerPssKb` | {'int': 2828} |
| `playwrightWorkerPssKb` | {'int': 2828} |
| `sandHostPssKb` | {'int': 2828} |
| `sessionSyncPssKb` | {'int': 2828} |
| `storeFusePssKb` | {'int': 2828} |
| `supervisorPssKb` | {'int': 2828} |
| `systemdJournaldPssKb` | {'int': 2828} |
| `systemdOtherPssKb` | {'int': 2828} |
| `trustAnchorsPssKb` | {'int': 2828} |
| `uaGovernorPssKb` | {'int': 2828} |
| `unrecognizedNodeProcesses` | {'int': 2828} |
| `unrecognizedNodePssKb` | {'int': 2828} |
| `unrecognizedOtherPssKb` | {'int': 2828} |
| `webBotAuthPssKb` | {'int': 2828} |
| `websockifyPssKb` | {'int': 2828} |
| `windowRouterPssKb` | {'int': 2828} |
| `x11vncPssKb` | {'int': 2828} |
| `xfcePanelPssKb` | {'int': 2828} |
| `xfwm4PssKb` | {'int': 2828} |
| `xvfbPssKb` | {'int': 2828} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 567} |
| `kind` | {'str': 567} |
| `source` | {'str': 567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2828 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
