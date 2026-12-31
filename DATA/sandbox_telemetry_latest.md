# sandbox_telemetry_parse — 2026-12-31 06:09:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4244196 lines=6038
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2739 |
| `process_role_sample` | 2739 |
| `store_fuse_start` | 548 |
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
| `chromeBrowserPssKb` | {'int': 2739} |
| `chromeGpuPssKb` | {'int': 2739} |
| `chromeOtherPssKb` | {'int': 2739} |
| `chromeProcesses` | {'int': 2739} |
| `chromeProfiles` | {'int': 2739} |
| `chromeRendererMaxPssKb` | {'int': 2739} |
| `chromeRendererPssKb` | {'int': 2739} |
| `chromeRenderers` | {'int': 2739} |
| `chromeTabs` | {'int': 2739} |
| `chromeTabsProbedProfiles` | {'int': 2739} |
| `chromeUtilityPssKb` | {'int': 2739} |
| `desktopPssKb` | {'int': 2739} |
| `hostPssKb` | {'int': 2739} |
| `initMode` | {'str': 2739} |
| `kind` | {'str': 2739} |
| `memAvailableKb` | {'int': 2739} |
| `memTotalKb` | {'int': 2739} |
| `memoryTuning` | {'bool': 2739} |
| `otherPssKb` | {'int': 2739} |
| `processes` | {'int': 2739} |
| `pssFallbackProcesses` | {'int': 2739} |
| `pssShmemKb` | {'int': 2739} |
| `shmemKb` | {'int': 2739} |
| `systemdProcesses` | {'int': 2739} |
| `systemdPssKb` | {'int': 2739} |
| `tmpfsDevShmKb` | {'int': 2739} |
| `tmpfsOtherKb` | {'int': 2739} |
| `tmpfsRunKb` | {'int': 2739} |
| `tmpfsRunUserKb` | {'int': 2739} |
| `tmpfsTailnetKb` | {'int': 2739} |
| `tmpfsTotalUsedKb` | {'int': 2739} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2739} |
| `boundedLogPssKb` | {'int': 2739} |
| `boxNodeOtherPssKb` | {'int': 2739} |
| `boxSystemPssKb` | {'int': 2739} |
| `cookiePersistPssKb` | {'int': 2739} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2739} |
| `desktopOtherPssKb` | {'int': 2739} |
| `egressTunnelPssKb` | {'int': 2739} |
| `execDaemonPrimaryPssKb` | {'int': 2739} |
| `execDaemonWindowProcesses` | {'int': 2739} |
| `execDaemonWindowPssKb` | {'int': 2739} |
| `exitWatchPssKb` | {'int': 2739} |
| `kind` | {'str': 2739} |
| `memoryTuning` | {'bool': 2739} |
| `memoryWatchPssKb` | {'int': 2739} |
| `picomPssKb` | {'int': 2739} |
| `playwrightServerPssKb` | {'int': 2739} |
| `playwrightWorkerPssKb` | {'int': 2739} |
| `sandHostPssKb` | {'int': 2739} |
| `sessionSyncPssKb` | {'int': 2739} |
| `storeFusePssKb` | {'int': 2739} |
| `supervisorPssKb` | {'int': 2739} |
| `systemdJournaldPssKb` | {'int': 2739} |
| `systemdOtherPssKb` | {'int': 2739} |
| `trustAnchorsPssKb` | {'int': 2739} |
| `uaGovernorPssKb` | {'int': 2739} |
| `unrecognizedNodeProcesses` | {'int': 2739} |
| `unrecognizedNodePssKb` | {'int': 2739} |
| `unrecognizedOtherPssKb` | {'int': 2739} |
| `webBotAuthPssKb` | {'int': 2739} |
| `websockifyPssKb` | {'int': 2739} |
| `windowRouterPssKb` | {'int': 2739} |
| `x11vncPssKb` | {'int': 2739} |
| `xfcePanelPssKb` | {'int': 2739} |
| `xfwm4PssKb` | {'int': 2739} |
| `xvfbPssKb` | {'int': 2739} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 548} |
| `kind` | {'str': 548} |
| `source` | {'str': 548} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2739 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
