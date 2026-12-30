# sandbox_telemetry_parse — 2026-12-30 02:32:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2426126 lines=3447
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1566 |
| `process_role_sample` | 1566 |
| `store_fuse_start` | 307 |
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
| `chromeBrowserPssKb` | {'int': 1566} |
| `chromeGpuPssKb` | {'int': 1566} |
| `chromeOtherPssKb` | {'int': 1566} |
| `chromeProcesses` | {'int': 1566} |
| `chromeProfiles` | {'int': 1566} |
| `chromeRendererMaxPssKb` | {'int': 1566} |
| `chromeRendererPssKb` | {'int': 1566} |
| `chromeRenderers` | {'int': 1566} |
| `chromeTabs` | {'int': 1566} |
| `chromeTabsProbedProfiles` | {'int': 1566} |
| `chromeUtilityPssKb` | {'int': 1566} |
| `desktopPssKb` | {'int': 1566} |
| `hostPssKb` | {'int': 1566} |
| `initMode` | {'str': 1566} |
| `kind` | {'str': 1566} |
| `memAvailableKb` | {'int': 1566} |
| `memTotalKb` | {'int': 1566} |
| `memoryTuning` | {'bool': 1566} |
| `otherPssKb` | {'int': 1566} |
| `processes` | {'int': 1566} |
| `pssFallbackProcesses` | {'int': 1566} |
| `pssShmemKb` | {'int': 1566} |
| `shmemKb` | {'int': 1566} |
| `systemdProcesses` | {'int': 1566} |
| `systemdPssKb` | {'int': 1566} |
| `tmpfsDevShmKb` | {'int': 1566} |
| `tmpfsOtherKb` | {'int': 1566} |
| `tmpfsRunKb` | {'int': 1566} |
| `tmpfsRunUserKb` | {'int': 1566} |
| `tmpfsTailnetKb` | {'int': 1566} |
| `tmpfsTotalUsedKb` | {'int': 1566} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1566} |
| `boundedLogPssKb` | {'int': 1566} |
| `boxNodeOtherPssKb` | {'int': 1566} |
| `boxSystemPssKb` | {'int': 1566} |
| `cookiePersistPssKb` | {'int': 1566} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1566} |
| `desktopOtherPssKb` | {'int': 1566} |
| `egressTunnelPssKb` | {'int': 1566} |
| `execDaemonPrimaryPssKb` | {'int': 1566} |
| `execDaemonWindowProcesses` | {'int': 1566} |
| `execDaemonWindowPssKb` | {'int': 1566} |
| `exitWatchPssKb` | {'int': 1566} |
| `kind` | {'str': 1566} |
| `memoryTuning` | {'bool': 1566} |
| `memoryWatchPssKb` | {'int': 1566} |
| `picomPssKb` | {'int': 1566} |
| `playwrightServerPssKb` | {'int': 1566} |
| `playwrightWorkerPssKb` | {'int': 1566} |
| `sandHostPssKb` | {'int': 1566} |
| `sessionSyncPssKb` | {'int': 1566} |
| `storeFusePssKb` | {'int': 1566} |
| `supervisorPssKb` | {'int': 1566} |
| `systemdJournaldPssKb` | {'int': 1566} |
| `systemdOtherPssKb` | {'int': 1566} |
| `trustAnchorsPssKb` | {'int': 1566} |
| `uaGovernorPssKb` | {'int': 1566} |
| `unrecognizedNodeProcesses` | {'int': 1566} |
| `unrecognizedNodePssKb` | {'int': 1566} |
| `unrecognizedOtherPssKb` | {'int': 1566} |
| `webBotAuthPssKb` | {'int': 1566} |
| `websockifyPssKb` | {'int': 1566} |
| `windowRouterPssKb` | {'int': 1566} |
| `x11vncPssKb` | {'int': 1566} |
| `xfcePanelPssKb` | {'int': 1566} |
| `xfwm4PssKb` | {'int': 1566} |
| `xvfbPssKb` | {'int': 1566} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 307} |
| `kind` | {'str': 307} |
| `source` | {'str': 307} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1566 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
