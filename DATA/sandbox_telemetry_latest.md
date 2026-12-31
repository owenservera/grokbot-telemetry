# sandbox_telemetry_parse — 2026-12-31 08:37:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4394620 lines=6253
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2836 |
| `process_role_sample` | 2836 |
| `store_fuse_start` | 569 |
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
| `chromeBrowserPssKb` | {'int': 2836} |
| `chromeGpuPssKb` | {'int': 2836} |
| `chromeOtherPssKb` | {'int': 2836} |
| `chromeProcesses` | {'int': 2836} |
| `chromeProfiles` | {'int': 2836} |
| `chromeRendererMaxPssKb` | {'int': 2836} |
| `chromeRendererPssKb` | {'int': 2836} |
| `chromeRenderers` | {'int': 2836} |
| `chromeTabs` | {'int': 2836} |
| `chromeTabsProbedProfiles` | {'int': 2836} |
| `chromeUtilityPssKb` | {'int': 2836} |
| `desktopPssKb` | {'int': 2836} |
| `hostPssKb` | {'int': 2836} |
| `initMode` | {'str': 2836} |
| `kind` | {'str': 2836} |
| `memAvailableKb` | {'int': 2836} |
| `memTotalKb` | {'int': 2836} |
| `memoryTuning` | {'bool': 2836} |
| `otherPssKb` | {'int': 2836} |
| `processes` | {'int': 2836} |
| `pssFallbackProcesses` | {'int': 2836} |
| `pssShmemKb` | {'int': 2836} |
| `shmemKb` | {'int': 2836} |
| `systemdProcesses` | {'int': 2836} |
| `systemdPssKb` | {'int': 2836} |
| `tmpfsDevShmKb` | {'int': 2836} |
| `tmpfsOtherKb` | {'int': 2836} |
| `tmpfsRunKb` | {'int': 2836} |
| `tmpfsRunUserKb` | {'int': 2836} |
| `tmpfsTailnetKb` | {'int': 2836} |
| `tmpfsTotalUsedKb` | {'int': 2836} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2836} |
| `boundedLogPssKb` | {'int': 2836} |
| `boxNodeOtherPssKb` | {'int': 2836} |
| `boxSystemPssKb` | {'int': 2836} |
| `cookiePersistPssKb` | {'int': 2836} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2836} |
| `desktopOtherPssKb` | {'int': 2836} |
| `egressTunnelPssKb` | {'int': 2836} |
| `execDaemonPrimaryPssKb` | {'int': 2836} |
| `execDaemonWindowProcesses` | {'int': 2836} |
| `execDaemonWindowPssKb` | {'int': 2836} |
| `exitWatchPssKb` | {'int': 2836} |
| `kind` | {'str': 2836} |
| `memoryTuning` | {'bool': 2836} |
| `memoryWatchPssKb` | {'int': 2836} |
| `picomPssKb` | {'int': 2836} |
| `playwrightServerPssKb` | {'int': 2836} |
| `playwrightWorkerPssKb` | {'int': 2836} |
| `sandHostPssKb` | {'int': 2836} |
| `sessionSyncPssKb` | {'int': 2836} |
| `storeFusePssKb` | {'int': 2836} |
| `supervisorPssKb` | {'int': 2836} |
| `systemdJournaldPssKb` | {'int': 2836} |
| `systemdOtherPssKb` | {'int': 2836} |
| `trustAnchorsPssKb` | {'int': 2836} |
| `uaGovernorPssKb` | {'int': 2836} |
| `unrecognizedNodeProcesses` | {'int': 2836} |
| `unrecognizedNodePssKb` | {'int': 2836} |
| `unrecognizedOtherPssKb` | {'int': 2836} |
| `webBotAuthPssKb` | {'int': 2836} |
| `websockifyPssKb` | {'int': 2836} |
| `windowRouterPssKb` | {'int': 2836} |
| `x11vncPssKb` | {'int': 2836} |
| `xfcePanelPssKb` | {'int': 2836} |
| `xfwm4PssKb` | {'int': 2836} |
| `xvfbPssKb` | {'int': 2836} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 569} |
| `kind` | {'str': 569} |
| `source` | {'str': 569} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2836 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
