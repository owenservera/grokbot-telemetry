# sandbox_telemetry_parse — 2026-12-29 14:44:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1626140 lines=2322
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1049 |
| `process_role_sample` | 1049 |
| `store_fuse_start` | 216 |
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
| `chromeBrowserPssKb` | {'int': 1049} |
| `chromeGpuPssKb` | {'int': 1049} |
| `chromeOtherPssKb` | {'int': 1049} |
| `chromeProcesses` | {'int': 1049} |
| `chromeProfiles` | {'int': 1049} |
| `chromeRendererMaxPssKb` | {'int': 1049} |
| `chromeRendererPssKb` | {'int': 1049} |
| `chromeRenderers` | {'int': 1049} |
| `chromeTabs` | {'int': 1049} |
| `chromeTabsProbedProfiles` | {'int': 1049} |
| `chromeUtilityPssKb` | {'int': 1049} |
| `desktopPssKb` | {'int': 1049} |
| `hostPssKb` | {'int': 1049} |
| `initMode` | {'str': 1049} |
| `kind` | {'str': 1049} |
| `memAvailableKb` | {'int': 1049} |
| `memTotalKb` | {'int': 1049} |
| `memoryTuning` | {'bool': 1049} |
| `otherPssKb` | {'int': 1049} |
| `processes` | {'int': 1049} |
| `pssFallbackProcesses` | {'int': 1049} |
| `pssShmemKb` | {'int': 1049} |
| `shmemKb` | {'int': 1049} |
| `systemdProcesses` | {'int': 1049} |
| `systemdPssKb` | {'int': 1049} |
| `tmpfsDevShmKb` | {'int': 1049} |
| `tmpfsOtherKb` | {'int': 1049} |
| `tmpfsRunKb` | {'int': 1049} |
| `tmpfsRunUserKb` | {'int': 1049} |
| `tmpfsTailnetKb` | {'int': 1049} |
| `tmpfsTotalUsedKb` | {'int': 1049} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1049} |
| `boundedLogPssKb` | {'int': 1049} |
| `boxNodeOtherPssKb` | {'int': 1049} |
| `boxSystemPssKb` | {'int': 1049} |
| `cookiePersistPssKb` | {'int': 1049} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1049} |
| `desktopOtherPssKb` | {'int': 1049} |
| `egressTunnelPssKb` | {'int': 1049} |
| `execDaemonPrimaryPssKb` | {'int': 1049} |
| `execDaemonWindowProcesses` | {'int': 1049} |
| `execDaemonWindowPssKb` | {'int': 1049} |
| `exitWatchPssKb` | {'int': 1049} |
| `kind` | {'str': 1049} |
| `memoryTuning` | {'bool': 1049} |
| `memoryWatchPssKb` | {'int': 1049} |
| `picomPssKb` | {'int': 1049} |
| `playwrightServerPssKb` | {'int': 1049} |
| `playwrightWorkerPssKb` | {'int': 1049} |
| `sandHostPssKb` | {'int': 1049} |
| `sessionSyncPssKb` | {'int': 1049} |
| `storeFusePssKb` | {'int': 1049} |
| `supervisorPssKb` | {'int': 1049} |
| `systemdJournaldPssKb` | {'int': 1049} |
| `systemdOtherPssKb` | {'int': 1049} |
| `trustAnchorsPssKb` | {'int': 1049} |
| `uaGovernorPssKb` | {'int': 1049} |
| `unrecognizedNodeProcesses` | {'int': 1049} |
| `unrecognizedNodePssKb` | {'int': 1049} |
| `unrecognizedOtherPssKb` | {'int': 1049} |
| `webBotAuthPssKb` | {'int': 1049} |
| `websockifyPssKb` | {'int': 1049} |
| `windowRouterPssKb` | {'int': 1049} |
| `x11vncPssKb` | {'int': 1049} |
| `xfcePanelPssKb` | {'int': 1049} |
| `xfwm4PssKb` | {'int': 1049} |
| `xvfbPssKb` | {'int': 1049} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 216} |
| `kind` | {'str': 216} |
| `source` | {'str': 216} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1049 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
