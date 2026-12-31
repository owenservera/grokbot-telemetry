# sandbox_telemetry_parse — 2026-12-31 08:12:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4368214 lines=6215
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2819 |
| `process_role_sample` | 2819 |
| `store_fuse_start` | 565 |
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
| `chromeBrowserPssKb` | {'int': 2819} |
| `chromeGpuPssKb` | {'int': 2819} |
| `chromeOtherPssKb` | {'int': 2819} |
| `chromeProcesses` | {'int': 2819} |
| `chromeProfiles` | {'int': 2819} |
| `chromeRendererMaxPssKb` | {'int': 2819} |
| `chromeRendererPssKb` | {'int': 2819} |
| `chromeRenderers` | {'int': 2819} |
| `chromeTabs` | {'int': 2819} |
| `chromeTabsProbedProfiles` | {'int': 2819} |
| `chromeUtilityPssKb` | {'int': 2819} |
| `desktopPssKb` | {'int': 2819} |
| `hostPssKb` | {'int': 2819} |
| `initMode` | {'str': 2819} |
| `kind` | {'str': 2819} |
| `memAvailableKb` | {'int': 2819} |
| `memTotalKb` | {'int': 2819} |
| `memoryTuning` | {'bool': 2819} |
| `otherPssKb` | {'int': 2819} |
| `processes` | {'int': 2819} |
| `pssFallbackProcesses` | {'int': 2819} |
| `pssShmemKb` | {'int': 2819} |
| `shmemKb` | {'int': 2819} |
| `systemdProcesses` | {'int': 2819} |
| `systemdPssKb` | {'int': 2819} |
| `tmpfsDevShmKb` | {'int': 2819} |
| `tmpfsOtherKb` | {'int': 2819} |
| `tmpfsRunKb` | {'int': 2819} |
| `tmpfsRunUserKb` | {'int': 2819} |
| `tmpfsTailnetKb` | {'int': 2819} |
| `tmpfsTotalUsedKb` | {'int': 2819} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2819} |
| `boundedLogPssKb` | {'int': 2819} |
| `boxNodeOtherPssKb` | {'int': 2819} |
| `boxSystemPssKb` | {'int': 2819} |
| `cookiePersistPssKb` | {'int': 2819} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2819} |
| `desktopOtherPssKb` | {'int': 2819} |
| `egressTunnelPssKb` | {'int': 2819} |
| `execDaemonPrimaryPssKb` | {'int': 2819} |
| `execDaemonWindowProcesses` | {'int': 2819} |
| `execDaemonWindowPssKb` | {'int': 2819} |
| `exitWatchPssKb` | {'int': 2819} |
| `kind` | {'str': 2819} |
| `memoryTuning` | {'bool': 2819} |
| `memoryWatchPssKb` | {'int': 2819} |
| `picomPssKb` | {'int': 2819} |
| `playwrightServerPssKb` | {'int': 2819} |
| `playwrightWorkerPssKb` | {'int': 2819} |
| `sandHostPssKb` | {'int': 2819} |
| `sessionSyncPssKb` | {'int': 2819} |
| `storeFusePssKb` | {'int': 2819} |
| `supervisorPssKb` | {'int': 2819} |
| `systemdJournaldPssKb` | {'int': 2819} |
| `systemdOtherPssKb` | {'int': 2819} |
| `trustAnchorsPssKb` | {'int': 2819} |
| `uaGovernorPssKb` | {'int': 2819} |
| `unrecognizedNodeProcesses` | {'int': 2819} |
| `unrecognizedNodePssKb` | {'int': 2819} |
| `unrecognizedOtherPssKb` | {'int': 2819} |
| `webBotAuthPssKb` | {'int': 2819} |
| `websockifyPssKb` | {'int': 2819} |
| `windowRouterPssKb` | {'int': 2819} |
| `x11vncPssKb` | {'int': 2819} |
| `xfcePanelPssKb` | {'int': 2819} |
| `xfwm4PssKb` | {'int': 2819} |
| `xvfbPssKb` | {'int': 2819} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 565} |
| `kind` | {'str': 565} |
| `source` | {'str': 565} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2819 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
