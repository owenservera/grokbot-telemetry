# sandbox_telemetry_parse — 2026-12-31 01:14:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3924729 lines=5580
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2533 |
| `process_role_sample` | 2533 |
| `store_fuse_start` | 502 |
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
| `chromeBrowserPssKb` | {'int': 2533} |
| `chromeGpuPssKb` | {'int': 2533} |
| `chromeOtherPssKb` | {'int': 2533} |
| `chromeProcesses` | {'int': 2533} |
| `chromeProfiles` | {'int': 2533} |
| `chromeRendererMaxPssKb` | {'int': 2533} |
| `chromeRendererPssKb` | {'int': 2533} |
| `chromeRenderers` | {'int': 2533} |
| `chromeTabs` | {'int': 2533} |
| `chromeTabsProbedProfiles` | {'int': 2533} |
| `chromeUtilityPssKb` | {'int': 2533} |
| `desktopPssKb` | {'int': 2533} |
| `hostPssKb` | {'int': 2533} |
| `initMode` | {'str': 2533} |
| `kind` | {'str': 2533} |
| `memAvailableKb` | {'int': 2533} |
| `memTotalKb` | {'int': 2533} |
| `memoryTuning` | {'bool': 2533} |
| `otherPssKb` | {'int': 2533} |
| `processes` | {'int': 2533} |
| `pssFallbackProcesses` | {'int': 2533} |
| `pssShmemKb` | {'int': 2533} |
| `shmemKb` | {'int': 2533} |
| `systemdProcesses` | {'int': 2533} |
| `systemdPssKb` | {'int': 2533} |
| `tmpfsDevShmKb` | {'int': 2533} |
| `tmpfsOtherKb` | {'int': 2533} |
| `tmpfsRunKb` | {'int': 2533} |
| `tmpfsRunUserKb` | {'int': 2533} |
| `tmpfsTailnetKb` | {'int': 2533} |
| `tmpfsTotalUsedKb` | {'int': 2533} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2533} |
| `boundedLogPssKb` | {'int': 2533} |
| `boxNodeOtherPssKb` | {'int': 2533} |
| `boxSystemPssKb` | {'int': 2533} |
| `cookiePersistPssKb` | {'int': 2533} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2533} |
| `desktopOtherPssKb` | {'int': 2533} |
| `egressTunnelPssKb` | {'int': 2533} |
| `execDaemonPrimaryPssKb` | {'int': 2533} |
| `execDaemonWindowProcesses` | {'int': 2533} |
| `execDaemonWindowPssKb` | {'int': 2533} |
| `exitWatchPssKb` | {'int': 2533} |
| `kind` | {'str': 2533} |
| `memoryTuning` | {'bool': 2533} |
| `memoryWatchPssKb` | {'int': 2533} |
| `picomPssKb` | {'int': 2533} |
| `playwrightServerPssKb` | {'int': 2533} |
| `playwrightWorkerPssKb` | {'int': 2533} |
| `sandHostPssKb` | {'int': 2533} |
| `sessionSyncPssKb` | {'int': 2533} |
| `storeFusePssKb` | {'int': 2533} |
| `supervisorPssKb` | {'int': 2533} |
| `systemdJournaldPssKb` | {'int': 2533} |
| `systemdOtherPssKb` | {'int': 2533} |
| `trustAnchorsPssKb` | {'int': 2533} |
| `uaGovernorPssKb` | {'int': 2533} |
| `unrecognizedNodeProcesses` | {'int': 2533} |
| `unrecognizedNodePssKb` | {'int': 2533} |
| `unrecognizedOtherPssKb` | {'int': 2533} |
| `webBotAuthPssKb` | {'int': 2533} |
| `websockifyPssKb` | {'int': 2533} |
| `windowRouterPssKb` | {'int': 2533} |
| `x11vncPssKb` | {'int': 2533} |
| `xfcePanelPssKb` | {'int': 2533} |
| `xfwm4PssKb` | {'int': 2533} |
| `xvfbPssKb` | {'int': 2533} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 502} |
| `kind` | {'str': 502} |
| `source` | {'str': 502} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2533 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
