# sandbox_telemetry_parse — 2026-12-29 21:42:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2114722 lines=3004
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1365 |
| `process_role_sample` | 1365 |
| `store_fuse_start` | 266 |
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
| `chromeBrowserPssKb` | {'int': 1365} |
| `chromeGpuPssKb` | {'int': 1365} |
| `chromeOtherPssKb` | {'int': 1365} |
| `chromeProcesses` | {'int': 1365} |
| `chromeProfiles` | {'int': 1365} |
| `chromeRendererMaxPssKb` | {'int': 1365} |
| `chromeRendererPssKb` | {'int': 1365} |
| `chromeRenderers` | {'int': 1365} |
| `chromeTabs` | {'int': 1365} |
| `chromeTabsProbedProfiles` | {'int': 1365} |
| `chromeUtilityPssKb` | {'int': 1365} |
| `desktopPssKb` | {'int': 1365} |
| `hostPssKb` | {'int': 1365} |
| `initMode` | {'str': 1365} |
| `kind` | {'str': 1365} |
| `memAvailableKb` | {'int': 1365} |
| `memTotalKb` | {'int': 1365} |
| `memoryTuning` | {'bool': 1365} |
| `otherPssKb` | {'int': 1365} |
| `processes` | {'int': 1365} |
| `pssFallbackProcesses` | {'int': 1365} |
| `pssShmemKb` | {'int': 1365} |
| `shmemKb` | {'int': 1365} |
| `systemdProcesses` | {'int': 1365} |
| `systemdPssKb` | {'int': 1365} |
| `tmpfsDevShmKb` | {'int': 1365} |
| `tmpfsOtherKb` | {'int': 1365} |
| `tmpfsRunKb` | {'int': 1365} |
| `tmpfsRunUserKb` | {'int': 1365} |
| `tmpfsTailnetKb` | {'int': 1365} |
| `tmpfsTotalUsedKb` | {'int': 1365} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1365} |
| `boundedLogPssKb` | {'int': 1365} |
| `boxNodeOtherPssKb` | {'int': 1365} |
| `boxSystemPssKb` | {'int': 1365} |
| `cookiePersistPssKb` | {'int': 1365} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1365} |
| `desktopOtherPssKb` | {'int': 1365} |
| `egressTunnelPssKb` | {'int': 1365} |
| `execDaemonPrimaryPssKb` | {'int': 1365} |
| `execDaemonWindowProcesses` | {'int': 1365} |
| `execDaemonWindowPssKb` | {'int': 1365} |
| `exitWatchPssKb` | {'int': 1365} |
| `kind` | {'str': 1365} |
| `memoryTuning` | {'bool': 1365} |
| `memoryWatchPssKb` | {'int': 1365} |
| `picomPssKb` | {'int': 1365} |
| `playwrightServerPssKb` | {'int': 1365} |
| `playwrightWorkerPssKb` | {'int': 1365} |
| `sandHostPssKb` | {'int': 1365} |
| `sessionSyncPssKb` | {'int': 1365} |
| `storeFusePssKb` | {'int': 1365} |
| `supervisorPssKb` | {'int': 1365} |
| `systemdJournaldPssKb` | {'int': 1365} |
| `systemdOtherPssKb` | {'int': 1365} |
| `trustAnchorsPssKb` | {'int': 1365} |
| `uaGovernorPssKb` | {'int': 1365} |
| `unrecognizedNodeProcesses` | {'int': 1365} |
| `unrecognizedNodePssKb` | {'int': 1365} |
| `unrecognizedOtherPssKb` | {'int': 1365} |
| `webBotAuthPssKb` | {'int': 1365} |
| `websockifyPssKb` | {'int': 1365} |
| `windowRouterPssKb` | {'int': 1365} |
| `x11vncPssKb` | {'int': 1365} |
| `xfcePanelPssKb` | {'int': 1365} |
| `xfwm4PssKb` | {'int': 1365} |
| `xvfbPssKb` | {'int': 1365} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 266} |
| `kind` | {'str': 266} |
| `source` | {'str': 266} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1365 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
