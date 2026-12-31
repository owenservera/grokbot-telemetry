# sandbox_telemetry_parse — 2026-12-31 06:26:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4267385 lines=6070
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2754 |
| `process_role_sample` | 2754 |
| `store_fuse_start` | 550 |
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
| `chromeBrowserPssKb` | {'int': 2754} |
| `chromeGpuPssKb` | {'int': 2754} |
| `chromeOtherPssKb` | {'int': 2754} |
| `chromeProcesses` | {'int': 2754} |
| `chromeProfiles` | {'int': 2754} |
| `chromeRendererMaxPssKb` | {'int': 2754} |
| `chromeRendererPssKb` | {'int': 2754} |
| `chromeRenderers` | {'int': 2754} |
| `chromeTabs` | {'int': 2754} |
| `chromeTabsProbedProfiles` | {'int': 2754} |
| `chromeUtilityPssKb` | {'int': 2754} |
| `desktopPssKb` | {'int': 2754} |
| `hostPssKb` | {'int': 2754} |
| `initMode` | {'str': 2754} |
| `kind` | {'str': 2754} |
| `memAvailableKb` | {'int': 2754} |
| `memTotalKb` | {'int': 2754} |
| `memoryTuning` | {'bool': 2754} |
| `otherPssKb` | {'int': 2754} |
| `processes` | {'int': 2754} |
| `pssFallbackProcesses` | {'int': 2754} |
| `pssShmemKb` | {'int': 2754} |
| `shmemKb` | {'int': 2754} |
| `systemdProcesses` | {'int': 2754} |
| `systemdPssKb` | {'int': 2754} |
| `tmpfsDevShmKb` | {'int': 2754} |
| `tmpfsOtherKb` | {'int': 2754} |
| `tmpfsRunKb` | {'int': 2754} |
| `tmpfsRunUserKb` | {'int': 2754} |
| `tmpfsTailnetKb` | {'int': 2754} |
| `tmpfsTotalUsedKb` | {'int': 2754} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2754} |
| `boundedLogPssKb` | {'int': 2754} |
| `boxNodeOtherPssKb` | {'int': 2754} |
| `boxSystemPssKb` | {'int': 2754} |
| `cookiePersistPssKb` | {'int': 2754} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2754} |
| `desktopOtherPssKb` | {'int': 2754} |
| `egressTunnelPssKb` | {'int': 2754} |
| `execDaemonPrimaryPssKb` | {'int': 2754} |
| `execDaemonWindowProcesses` | {'int': 2754} |
| `execDaemonWindowPssKb` | {'int': 2754} |
| `exitWatchPssKb` | {'int': 2754} |
| `kind` | {'str': 2754} |
| `memoryTuning` | {'bool': 2754} |
| `memoryWatchPssKb` | {'int': 2754} |
| `picomPssKb` | {'int': 2754} |
| `playwrightServerPssKb` | {'int': 2754} |
| `playwrightWorkerPssKb` | {'int': 2754} |
| `sandHostPssKb` | {'int': 2754} |
| `sessionSyncPssKb` | {'int': 2754} |
| `storeFusePssKb` | {'int': 2754} |
| `supervisorPssKb` | {'int': 2754} |
| `systemdJournaldPssKb` | {'int': 2754} |
| `systemdOtherPssKb` | {'int': 2754} |
| `trustAnchorsPssKb` | {'int': 2754} |
| `uaGovernorPssKb` | {'int': 2754} |
| `unrecognizedNodeProcesses` | {'int': 2754} |
| `unrecognizedNodePssKb` | {'int': 2754} |
| `unrecognizedOtherPssKb` | {'int': 2754} |
| `webBotAuthPssKb` | {'int': 2754} |
| `websockifyPssKb` | {'int': 2754} |
| `windowRouterPssKb` | {'int': 2754} |
| `x11vncPssKb` | {'int': 2754} |
| `xfcePanelPssKb` | {'int': 2754} |
| `xfwm4PssKb` | {'int': 2754} |
| `xvfbPssKb` | {'int': 2754} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 550} |
| `kind` | {'str': 550} |
| `source` | {'str': 550} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2754 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
