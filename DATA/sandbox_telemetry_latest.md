# sandbox_telemetry_parse — 2026-12-31 04:31:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4131278 lines=5880
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2666 |
| `process_role_sample` | 2666 |
| `store_fuse_start` | 536 |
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
| `chromeBrowserPssKb` | {'int': 2666} |
| `chromeGpuPssKb` | {'int': 2666} |
| `chromeOtherPssKb` | {'int': 2666} |
| `chromeProcesses` | {'int': 2666} |
| `chromeProfiles` | {'int': 2666} |
| `chromeRendererMaxPssKb` | {'int': 2666} |
| `chromeRendererPssKb` | {'int': 2666} |
| `chromeRenderers` | {'int': 2666} |
| `chromeTabs` | {'int': 2666} |
| `chromeTabsProbedProfiles` | {'int': 2666} |
| `chromeUtilityPssKb` | {'int': 2666} |
| `desktopPssKb` | {'int': 2666} |
| `hostPssKb` | {'int': 2666} |
| `initMode` | {'str': 2666} |
| `kind` | {'str': 2666} |
| `memAvailableKb` | {'int': 2666} |
| `memTotalKb` | {'int': 2666} |
| `memoryTuning` | {'bool': 2666} |
| `otherPssKb` | {'int': 2666} |
| `processes` | {'int': 2666} |
| `pssFallbackProcesses` | {'int': 2666} |
| `pssShmemKb` | {'int': 2666} |
| `shmemKb` | {'int': 2666} |
| `systemdProcesses` | {'int': 2666} |
| `systemdPssKb` | {'int': 2666} |
| `tmpfsDevShmKb` | {'int': 2666} |
| `tmpfsOtherKb` | {'int': 2666} |
| `tmpfsRunKb` | {'int': 2666} |
| `tmpfsRunUserKb` | {'int': 2666} |
| `tmpfsTailnetKb` | {'int': 2666} |
| `tmpfsTotalUsedKb` | {'int': 2666} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2666} |
| `boundedLogPssKb` | {'int': 2666} |
| `boxNodeOtherPssKb` | {'int': 2666} |
| `boxSystemPssKb` | {'int': 2666} |
| `cookiePersistPssKb` | {'int': 2666} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2666} |
| `desktopOtherPssKb` | {'int': 2666} |
| `egressTunnelPssKb` | {'int': 2666} |
| `execDaemonPrimaryPssKb` | {'int': 2666} |
| `execDaemonWindowProcesses` | {'int': 2666} |
| `execDaemonWindowPssKb` | {'int': 2666} |
| `exitWatchPssKb` | {'int': 2666} |
| `kind` | {'str': 2666} |
| `memoryTuning` | {'bool': 2666} |
| `memoryWatchPssKb` | {'int': 2666} |
| `picomPssKb` | {'int': 2666} |
| `playwrightServerPssKb` | {'int': 2666} |
| `playwrightWorkerPssKb` | {'int': 2666} |
| `sandHostPssKb` | {'int': 2666} |
| `sessionSyncPssKb` | {'int': 2666} |
| `storeFusePssKb` | {'int': 2666} |
| `supervisorPssKb` | {'int': 2666} |
| `systemdJournaldPssKb` | {'int': 2666} |
| `systemdOtherPssKb` | {'int': 2666} |
| `trustAnchorsPssKb` | {'int': 2666} |
| `uaGovernorPssKb` | {'int': 2666} |
| `unrecognizedNodeProcesses` | {'int': 2666} |
| `unrecognizedNodePssKb` | {'int': 2666} |
| `unrecognizedOtherPssKb` | {'int': 2666} |
| `webBotAuthPssKb` | {'int': 2666} |
| `websockifyPssKb` | {'int': 2666} |
| `windowRouterPssKb` | {'int': 2666} |
| `x11vncPssKb` | {'int': 2666} |
| `xfcePanelPssKb` | {'int': 2666} |
| `xfwm4PssKb` | {'int': 2666} |
| `xvfbPssKb` | {'int': 2666} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 536} |
| `kind` | {'str': 536} |
| `source` | {'str': 536} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2666 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
