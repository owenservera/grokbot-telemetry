# sandbox_telemetry_parse — 2026-12-31 11:32:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4592879 lines=6534
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2964 |
| `process_role_sample` | 2964 |
| `store_fuse_start` | 594 |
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
| `chromeBrowserPssKb` | {'int': 2964} |
| `chromeGpuPssKb` | {'int': 2964} |
| `chromeOtherPssKb` | {'int': 2964} |
| `chromeProcesses` | {'int': 2964} |
| `chromeProfiles` | {'int': 2964} |
| `chromeRendererMaxPssKb` | {'int': 2964} |
| `chromeRendererPssKb` | {'int': 2964} |
| `chromeRenderers` | {'int': 2964} |
| `chromeTabs` | {'int': 2964} |
| `chromeTabsProbedProfiles` | {'int': 2964} |
| `chromeUtilityPssKb` | {'int': 2964} |
| `desktopPssKb` | {'int': 2964} |
| `hostPssKb` | {'int': 2964} |
| `initMode` | {'str': 2964} |
| `kind` | {'str': 2964} |
| `memAvailableKb` | {'int': 2964} |
| `memTotalKb` | {'int': 2964} |
| `memoryTuning` | {'bool': 2964} |
| `otherPssKb` | {'int': 2964} |
| `processes` | {'int': 2964} |
| `pssFallbackProcesses` | {'int': 2964} |
| `pssShmemKb` | {'int': 2964} |
| `shmemKb` | {'int': 2964} |
| `systemdProcesses` | {'int': 2964} |
| `systemdPssKb` | {'int': 2964} |
| `tmpfsDevShmKb` | {'int': 2964} |
| `tmpfsOtherKb` | {'int': 2964} |
| `tmpfsRunKb` | {'int': 2964} |
| `tmpfsRunUserKb` | {'int': 2964} |
| `tmpfsTailnetKb` | {'int': 2964} |
| `tmpfsTotalUsedKb` | {'int': 2964} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2964} |
| `boundedLogPssKb` | {'int': 2964} |
| `boxNodeOtherPssKb` | {'int': 2964} |
| `boxSystemPssKb` | {'int': 2964} |
| `cookiePersistPssKb` | {'int': 2964} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2964} |
| `desktopOtherPssKb` | {'int': 2964} |
| `egressTunnelPssKb` | {'int': 2964} |
| `execDaemonPrimaryPssKb` | {'int': 2964} |
| `execDaemonWindowProcesses` | {'int': 2964} |
| `execDaemonWindowPssKb` | {'int': 2964} |
| `exitWatchPssKb` | {'int': 2964} |
| `kind` | {'str': 2964} |
| `memoryTuning` | {'bool': 2964} |
| `memoryWatchPssKb` | {'int': 2964} |
| `picomPssKb` | {'int': 2964} |
| `playwrightServerPssKb` | {'int': 2964} |
| `playwrightWorkerPssKb` | {'int': 2964} |
| `sandHostPssKb` | {'int': 2964} |
| `sessionSyncPssKb` | {'int': 2964} |
| `storeFusePssKb` | {'int': 2964} |
| `supervisorPssKb` | {'int': 2964} |
| `systemdJournaldPssKb` | {'int': 2964} |
| `systemdOtherPssKb` | {'int': 2964} |
| `trustAnchorsPssKb` | {'int': 2964} |
| `uaGovernorPssKb` | {'int': 2964} |
| `unrecognizedNodeProcesses` | {'int': 2964} |
| `unrecognizedNodePssKb` | {'int': 2964} |
| `unrecognizedOtherPssKb` | {'int': 2964} |
| `webBotAuthPssKb` | {'int': 2964} |
| `websockifyPssKb` | {'int': 2964} |
| `windowRouterPssKb` | {'int': 2964} |
| `x11vncPssKb` | {'int': 2964} |
| `xfcePanelPssKb` | {'int': 2964} |
| `xfwm4PssKb` | {'int': 2964} |
| `xvfbPssKb` | {'int': 2964} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 594} |
| `kind` | {'str': 594} |
| `source` | {'str': 594} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2964 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
