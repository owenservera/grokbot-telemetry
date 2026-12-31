# sandbox_telemetry_parse — 2026-12-31 19:55:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5113541 lines=7294
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3299 |
| `process_role_sample` | 3299 |
| `store_fuse_start` | 684 |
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
| `chromeBrowserPssKb` | {'int': 3299} |
| `chromeGpuPssKb` | {'int': 3299} |
| `chromeOtherPssKb` | {'int': 3299} |
| `chromeProcesses` | {'int': 3299} |
| `chromeProfiles` | {'int': 3299} |
| `chromeRendererMaxPssKb` | {'int': 3299} |
| `chromeRendererPssKb` | {'int': 3299} |
| `chromeRenderers` | {'int': 3299} |
| `chromeTabs` | {'int': 3299} |
| `chromeTabsProbedProfiles` | {'int': 3299} |
| `chromeUtilityPssKb` | {'int': 3299} |
| `desktopPssKb` | {'int': 3299} |
| `hostPssKb` | {'int': 3299} |
| `initMode` | {'str': 3299} |
| `kind` | {'str': 3299} |
| `memAvailableKb` | {'int': 3299} |
| `memTotalKb` | {'int': 3299} |
| `memoryTuning` | {'bool': 3299} |
| `otherPssKb` | {'int': 3299} |
| `processes` | {'int': 3299} |
| `pssFallbackProcesses` | {'int': 3299} |
| `pssShmemKb` | {'int': 3299} |
| `shmemKb` | {'int': 3299} |
| `systemdProcesses` | {'int': 3299} |
| `systemdPssKb` | {'int': 3299} |
| `tmpfsDevShmKb` | {'int': 3299} |
| `tmpfsOtherKb` | {'int': 3299} |
| `tmpfsRunKb` | {'int': 3299} |
| `tmpfsRunUserKb` | {'int': 3299} |
| `tmpfsTailnetKb` | {'int': 3299} |
| `tmpfsTotalUsedKb` | {'int': 3299} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3299} |
| `boundedLogPssKb` | {'int': 3299} |
| `boxNodeOtherPssKb` | {'int': 3299} |
| `boxSystemPssKb` | {'int': 3299} |
| `cookiePersistPssKb` | {'int': 3299} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3299} |
| `desktopOtherPssKb` | {'int': 3299} |
| `egressTunnelPssKb` | {'int': 3299} |
| `execDaemonPrimaryPssKb` | {'int': 3299} |
| `execDaemonWindowProcesses` | {'int': 3299} |
| `execDaemonWindowPssKb` | {'int': 3299} |
| `exitWatchPssKb` | {'int': 3299} |
| `kind` | {'str': 3299} |
| `memoryTuning` | {'bool': 3299} |
| `memoryWatchPssKb` | {'int': 3299} |
| `picomPssKb` | {'int': 3299} |
| `playwrightServerPssKb` | {'int': 3299} |
| `playwrightWorkerPssKb` | {'int': 3299} |
| `sandHostPssKb` | {'int': 3299} |
| `sessionSyncPssKb` | {'int': 3299} |
| `storeFusePssKb` | {'int': 3299} |
| `supervisorPssKb` | {'int': 3299} |
| `systemdJournaldPssKb` | {'int': 3299} |
| `systemdOtherPssKb` | {'int': 3299} |
| `trustAnchorsPssKb` | {'int': 3299} |
| `uaGovernorPssKb` | {'int': 3299} |
| `unrecognizedNodeProcesses` | {'int': 3299} |
| `unrecognizedNodePssKb` | {'int': 3299} |
| `unrecognizedOtherPssKb` | {'int': 3299} |
| `webBotAuthPssKb` | {'int': 3299} |
| `websockifyPssKb` | {'int': 3299} |
| `windowRouterPssKb` | {'int': 3299} |
| `x11vncPssKb` | {'int': 3299} |
| `xfcePanelPssKb` | {'int': 3299} |
| `xfwm4PssKb` | {'int': 3299} |
| `xvfbPssKb` | {'int': 3299} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 684} |
| `kind` | {'str': 684} |
| `source` | {'str': 684} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3299 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
