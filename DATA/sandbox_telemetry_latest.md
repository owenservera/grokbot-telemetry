# sandbox_telemetry_parse — 2026-12-29 21:14:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2074692 lines=2950
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1339 |
| `process_role_sample` | 1339 |
| `store_fuse_start` | 264 |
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
| `chromeBrowserPssKb` | {'int': 1339} |
| `chromeGpuPssKb` | {'int': 1339} |
| `chromeOtherPssKb` | {'int': 1339} |
| `chromeProcesses` | {'int': 1339} |
| `chromeProfiles` | {'int': 1339} |
| `chromeRendererMaxPssKb` | {'int': 1339} |
| `chromeRendererPssKb` | {'int': 1339} |
| `chromeRenderers` | {'int': 1339} |
| `chromeTabs` | {'int': 1339} |
| `chromeTabsProbedProfiles` | {'int': 1339} |
| `chromeUtilityPssKb` | {'int': 1339} |
| `desktopPssKb` | {'int': 1339} |
| `hostPssKb` | {'int': 1339} |
| `initMode` | {'str': 1339} |
| `kind` | {'str': 1339} |
| `memAvailableKb` | {'int': 1339} |
| `memTotalKb` | {'int': 1339} |
| `memoryTuning` | {'bool': 1339} |
| `otherPssKb` | {'int': 1339} |
| `processes` | {'int': 1339} |
| `pssFallbackProcesses` | {'int': 1339} |
| `pssShmemKb` | {'int': 1339} |
| `shmemKb` | {'int': 1339} |
| `systemdProcesses` | {'int': 1339} |
| `systemdPssKb` | {'int': 1339} |
| `tmpfsDevShmKb` | {'int': 1339} |
| `tmpfsOtherKb` | {'int': 1339} |
| `tmpfsRunKb` | {'int': 1339} |
| `tmpfsRunUserKb` | {'int': 1339} |
| `tmpfsTailnetKb` | {'int': 1339} |
| `tmpfsTotalUsedKb` | {'int': 1339} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1339} |
| `boundedLogPssKb` | {'int': 1339} |
| `boxNodeOtherPssKb` | {'int': 1339} |
| `boxSystemPssKb` | {'int': 1339} |
| `cookiePersistPssKb` | {'int': 1339} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1339} |
| `desktopOtherPssKb` | {'int': 1339} |
| `egressTunnelPssKb` | {'int': 1339} |
| `execDaemonPrimaryPssKb` | {'int': 1339} |
| `execDaemonWindowProcesses` | {'int': 1339} |
| `execDaemonWindowPssKb` | {'int': 1339} |
| `exitWatchPssKb` | {'int': 1339} |
| `kind` | {'str': 1339} |
| `memoryTuning` | {'bool': 1339} |
| `memoryWatchPssKb` | {'int': 1339} |
| `picomPssKb` | {'int': 1339} |
| `playwrightServerPssKb` | {'int': 1339} |
| `playwrightWorkerPssKb` | {'int': 1339} |
| `sandHostPssKb` | {'int': 1339} |
| `sessionSyncPssKb` | {'int': 1339} |
| `storeFusePssKb` | {'int': 1339} |
| `supervisorPssKb` | {'int': 1339} |
| `systemdJournaldPssKb` | {'int': 1339} |
| `systemdOtherPssKb` | {'int': 1339} |
| `trustAnchorsPssKb` | {'int': 1339} |
| `uaGovernorPssKb` | {'int': 1339} |
| `unrecognizedNodeProcesses` | {'int': 1339} |
| `unrecognizedNodePssKb` | {'int': 1339} |
| `unrecognizedOtherPssKb` | {'int': 1339} |
| `webBotAuthPssKb` | {'int': 1339} |
| `websockifyPssKb` | {'int': 1339} |
| `windowRouterPssKb` | {'int': 1339} |
| `x11vncPssKb` | {'int': 1339} |
| `xfcePanelPssKb` | {'int': 1339} |
| `xfwm4PssKb` | {'int': 1339} |
| `xvfbPssKb` | {'int': 1339} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 264} |
| `kind` | {'str': 264} |
| `source` | {'str': 264} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1339 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
