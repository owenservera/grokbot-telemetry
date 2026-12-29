# sandbox_telemetry_parse — 2026-12-29 19:19:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1944541 lines=2766
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1255 |
| `process_role_sample` | 1255 |
| `store_fuse_start` | 248 |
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
| `chromeBrowserPssKb` | {'int': 1255} |
| `chromeGpuPssKb` | {'int': 1255} |
| `chromeOtherPssKb` | {'int': 1255} |
| `chromeProcesses` | {'int': 1255} |
| `chromeProfiles` | {'int': 1255} |
| `chromeRendererMaxPssKb` | {'int': 1255} |
| `chromeRendererPssKb` | {'int': 1255} |
| `chromeRenderers` | {'int': 1255} |
| `chromeTabs` | {'int': 1255} |
| `chromeTabsProbedProfiles` | {'int': 1255} |
| `chromeUtilityPssKb` | {'int': 1255} |
| `desktopPssKb` | {'int': 1255} |
| `hostPssKb` | {'int': 1255} |
| `initMode` | {'str': 1255} |
| `kind` | {'str': 1255} |
| `memAvailableKb` | {'int': 1255} |
| `memTotalKb` | {'int': 1255} |
| `memoryTuning` | {'bool': 1255} |
| `otherPssKb` | {'int': 1255} |
| `processes` | {'int': 1255} |
| `pssFallbackProcesses` | {'int': 1255} |
| `pssShmemKb` | {'int': 1255} |
| `shmemKb` | {'int': 1255} |
| `systemdProcesses` | {'int': 1255} |
| `systemdPssKb` | {'int': 1255} |
| `tmpfsDevShmKb` | {'int': 1255} |
| `tmpfsOtherKb` | {'int': 1255} |
| `tmpfsRunKb` | {'int': 1255} |
| `tmpfsRunUserKb` | {'int': 1255} |
| `tmpfsTailnetKb` | {'int': 1255} |
| `tmpfsTotalUsedKb` | {'int': 1255} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1255} |
| `boundedLogPssKb` | {'int': 1255} |
| `boxNodeOtherPssKb` | {'int': 1255} |
| `boxSystemPssKb` | {'int': 1255} |
| `cookiePersistPssKb` | {'int': 1255} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1255} |
| `desktopOtherPssKb` | {'int': 1255} |
| `egressTunnelPssKb` | {'int': 1255} |
| `execDaemonPrimaryPssKb` | {'int': 1255} |
| `execDaemonWindowProcesses` | {'int': 1255} |
| `execDaemonWindowPssKb` | {'int': 1255} |
| `exitWatchPssKb` | {'int': 1255} |
| `kind` | {'str': 1255} |
| `memoryTuning` | {'bool': 1255} |
| `memoryWatchPssKb` | {'int': 1255} |
| `picomPssKb` | {'int': 1255} |
| `playwrightServerPssKb` | {'int': 1255} |
| `playwrightWorkerPssKb` | {'int': 1255} |
| `sandHostPssKb` | {'int': 1255} |
| `sessionSyncPssKb` | {'int': 1255} |
| `storeFusePssKb` | {'int': 1255} |
| `supervisorPssKb` | {'int': 1255} |
| `systemdJournaldPssKb` | {'int': 1255} |
| `systemdOtherPssKb` | {'int': 1255} |
| `trustAnchorsPssKb` | {'int': 1255} |
| `uaGovernorPssKb` | {'int': 1255} |
| `unrecognizedNodeProcesses` | {'int': 1255} |
| `unrecognizedNodePssKb` | {'int': 1255} |
| `unrecognizedOtherPssKb` | {'int': 1255} |
| `webBotAuthPssKb` | {'int': 1255} |
| `websockifyPssKb` | {'int': 1255} |
| `windowRouterPssKb` | {'int': 1255} |
| `x11vncPssKb` | {'int': 1255} |
| `xfcePanelPssKb` | {'int': 1255} |
| `xfwm4PssKb` | {'int': 1255} |
| `xvfbPssKb` | {'int': 1255} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 248} |
| `kind` | {'str': 248} |
| `source` | {'str': 248} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1255 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
