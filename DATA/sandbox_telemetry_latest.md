# sandbox_telemetry_parse — 2026-12-31 11:56:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4620716 lines=6573
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2982 |
| `process_role_sample` | 2982 |
| `store_fuse_start` | 597 |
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
| `chromeBrowserPssKb` | {'int': 2982} |
| `chromeGpuPssKb` | {'int': 2982} |
| `chromeOtherPssKb` | {'int': 2982} |
| `chromeProcesses` | {'int': 2982} |
| `chromeProfiles` | {'int': 2982} |
| `chromeRendererMaxPssKb` | {'int': 2982} |
| `chromeRendererPssKb` | {'int': 2982} |
| `chromeRenderers` | {'int': 2982} |
| `chromeTabs` | {'int': 2982} |
| `chromeTabsProbedProfiles` | {'int': 2982} |
| `chromeUtilityPssKb` | {'int': 2982} |
| `desktopPssKb` | {'int': 2982} |
| `hostPssKb` | {'int': 2982} |
| `initMode` | {'str': 2982} |
| `kind` | {'str': 2982} |
| `memAvailableKb` | {'int': 2982} |
| `memTotalKb` | {'int': 2982} |
| `memoryTuning` | {'bool': 2982} |
| `otherPssKb` | {'int': 2982} |
| `processes` | {'int': 2982} |
| `pssFallbackProcesses` | {'int': 2982} |
| `pssShmemKb` | {'int': 2982} |
| `shmemKb` | {'int': 2982} |
| `systemdProcesses` | {'int': 2982} |
| `systemdPssKb` | {'int': 2982} |
| `tmpfsDevShmKb` | {'int': 2982} |
| `tmpfsOtherKb` | {'int': 2982} |
| `tmpfsRunKb` | {'int': 2982} |
| `tmpfsRunUserKb` | {'int': 2982} |
| `tmpfsTailnetKb` | {'int': 2982} |
| `tmpfsTotalUsedKb` | {'int': 2982} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2982} |
| `boundedLogPssKb` | {'int': 2982} |
| `boxNodeOtherPssKb` | {'int': 2982} |
| `boxSystemPssKb` | {'int': 2982} |
| `cookiePersistPssKb` | {'int': 2982} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2982} |
| `desktopOtherPssKb` | {'int': 2982} |
| `egressTunnelPssKb` | {'int': 2982} |
| `execDaemonPrimaryPssKb` | {'int': 2982} |
| `execDaemonWindowProcesses` | {'int': 2982} |
| `execDaemonWindowPssKb` | {'int': 2982} |
| `exitWatchPssKb` | {'int': 2982} |
| `kind` | {'str': 2982} |
| `memoryTuning` | {'bool': 2982} |
| `memoryWatchPssKb` | {'int': 2982} |
| `picomPssKb` | {'int': 2982} |
| `playwrightServerPssKb` | {'int': 2982} |
| `playwrightWorkerPssKb` | {'int': 2982} |
| `sandHostPssKb` | {'int': 2982} |
| `sessionSyncPssKb` | {'int': 2982} |
| `storeFusePssKb` | {'int': 2982} |
| `supervisorPssKb` | {'int': 2982} |
| `systemdJournaldPssKb` | {'int': 2982} |
| `systemdOtherPssKb` | {'int': 2982} |
| `trustAnchorsPssKb` | {'int': 2982} |
| `uaGovernorPssKb` | {'int': 2982} |
| `unrecognizedNodeProcesses` | {'int': 2982} |
| `unrecognizedNodePssKb` | {'int': 2982} |
| `unrecognizedOtherPssKb` | {'int': 2982} |
| `webBotAuthPssKb` | {'int': 2982} |
| `websockifyPssKb` | {'int': 2982} |
| `windowRouterPssKb` | {'int': 2982} |
| `x11vncPssKb` | {'int': 2982} |
| `xfcePanelPssKb` | {'int': 2982} |
| `xfwm4PssKb` | {'int': 2982} |
| `xvfbPssKb` | {'int': 2982} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 597} |
| `kind` | {'str': 597} |
| `source` | {'str': 597} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2982 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
