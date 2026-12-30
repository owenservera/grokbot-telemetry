# sandbox_telemetry_parse — 2026-12-30 05:13:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2596757 lines=3691
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1676 |
| `process_role_sample` | 1676 |
| `store_fuse_start` | 331 |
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
| `chromeBrowserPssKb` | {'int': 1676} |
| `chromeGpuPssKb` | {'int': 1676} |
| `chromeOtherPssKb` | {'int': 1676} |
| `chromeProcesses` | {'int': 1676} |
| `chromeProfiles` | {'int': 1676} |
| `chromeRendererMaxPssKb` | {'int': 1676} |
| `chromeRendererPssKb` | {'int': 1676} |
| `chromeRenderers` | {'int': 1676} |
| `chromeTabs` | {'int': 1676} |
| `chromeTabsProbedProfiles` | {'int': 1676} |
| `chromeUtilityPssKb` | {'int': 1676} |
| `desktopPssKb` | {'int': 1676} |
| `hostPssKb` | {'int': 1676} |
| `initMode` | {'str': 1676} |
| `kind` | {'str': 1676} |
| `memAvailableKb` | {'int': 1676} |
| `memTotalKb` | {'int': 1676} |
| `memoryTuning` | {'bool': 1676} |
| `otherPssKb` | {'int': 1676} |
| `processes` | {'int': 1676} |
| `pssFallbackProcesses` | {'int': 1676} |
| `pssShmemKb` | {'int': 1676} |
| `shmemKb` | {'int': 1676} |
| `systemdProcesses` | {'int': 1676} |
| `systemdPssKb` | {'int': 1676} |
| `tmpfsDevShmKb` | {'int': 1676} |
| `tmpfsOtherKb` | {'int': 1676} |
| `tmpfsRunKb` | {'int': 1676} |
| `tmpfsRunUserKb` | {'int': 1676} |
| `tmpfsTailnetKb` | {'int': 1676} |
| `tmpfsTotalUsedKb` | {'int': 1676} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1676} |
| `boundedLogPssKb` | {'int': 1676} |
| `boxNodeOtherPssKb` | {'int': 1676} |
| `boxSystemPssKb` | {'int': 1676} |
| `cookiePersistPssKb` | {'int': 1676} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1676} |
| `desktopOtherPssKb` | {'int': 1676} |
| `egressTunnelPssKb` | {'int': 1676} |
| `execDaemonPrimaryPssKb` | {'int': 1676} |
| `execDaemonWindowProcesses` | {'int': 1676} |
| `execDaemonWindowPssKb` | {'int': 1676} |
| `exitWatchPssKb` | {'int': 1676} |
| `kind` | {'str': 1676} |
| `memoryTuning` | {'bool': 1676} |
| `memoryWatchPssKb` | {'int': 1676} |
| `picomPssKb` | {'int': 1676} |
| `playwrightServerPssKb` | {'int': 1676} |
| `playwrightWorkerPssKb` | {'int': 1676} |
| `sandHostPssKb` | {'int': 1676} |
| `sessionSyncPssKb` | {'int': 1676} |
| `storeFusePssKb` | {'int': 1676} |
| `supervisorPssKb` | {'int': 1676} |
| `systemdJournaldPssKb` | {'int': 1676} |
| `systemdOtherPssKb` | {'int': 1676} |
| `trustAnchorsPssKb` | {'int': 1676} |
| `uaGovernorPssKb` | {'int': 1676} |
| `unrecognizedNodeProcesses` | {'int': 1676} |
| `unrecognizedNodePssKb` | {'int': 1676} |
| `unrecognizedOtherPssKb` | {'int': 1676} |
| `webBotAuthPssKb` | {'int': 1676} |
| `websockifyPssKb` | {'int': 1676} |
| `windowRouterPssKb` | {'int': 1676} |
| `x11vncPssKb` | {'int': 1676} |
| `xfcePanelPssKb` | {'int': 1676} |
| `xfwm4PssKb` | {'int': 1676} |
| `xvfbPssKb` | {'int': 1676} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 331} |
| `kind` | {'str': 331} |
| `source` | {'str': 331} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1676 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
