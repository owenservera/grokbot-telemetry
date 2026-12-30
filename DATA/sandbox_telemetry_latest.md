# sandbox_telemetry_parse — 2026-12-30 18:53:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3499843 lines=4973
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2259 |
| `process_role_sample` | 2259 |
| `store_fuse_start` | 447 |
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
| `chromeBrowserPssKb` | {'int': 2259} |
| `chromeGpuPssKb` | {'int': 2259} |
| `chromeOtherPssKb` | {'int': 2259} |
| `chromeProcesses` | {'int': 2259} |
| `chromeProfiles` | {'int': 2259} |
| `chromeRendererMaxPssKb` | {'int': 2259} |
| `chromeRendererPssKb` | {'int': 2259} |
| `chromeRenderers` | {'int': 2259} |
| `chromeTabs` | {'int': 2259} |
| `chromeTabsProbedProfiles` | {'int': 2259} |
| `chromeUtilityPssKb` | {'int': 2259} |
| `desktopPssKb` | {'int': 2259} |
| `hostPssKb` | {'int': 2259} |
| `initMode` | {'str': 2259} |
| `kind` | {'str': 2259} |
| `memAvailableKb` | {'int': 2259} |
| `memTotalKb` | {'int': 2259} |
| `memoryTuning` | {'bool': 2259} |
| `otherPssKb` | {'int': 2259} |
| `processes` | {'int': 2259} |
| `pssFallbackProcesses` | {'int': 2259} |
| `pssShmemKb` | {'int': 2259} |
| `shmemKb` | {'int': 2259} |
| `systemdProcesses` | {'int': 2259} |
| `systemdPssKb` | {'int': 2259} |
| `tmpfsDevShmKb` | {'int': 2259} |
| `tmpfsOtherKb` | {'int': 2259} |
| `tmpfsRunKb` | {'int': 2259} |
| `tmpfsRunUserKb` | {'int': 2259} |
| `tmpfsTailnetKb` | {'int': 2259} |
| `tmpfsTotalUsedKb` | {'int': 2259} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2259} |
| `boundedLogPssKb` | {'int': 2259} |
| `boxNodeOtherPssKb` | {'int': 2259} |
| `boxSystemPssKb` | {'int': 2259} |
| `cookiePersistPssKb` | {'int': 2259} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2259} |
| `desktopOtherPssKb` | {'int': 2259} |
| `egressTunnelPssKb` | {'int': 2259} |
| `execDaemonPrimaryPssKb` | {'int': 2259} |
| `execDaemonWindowProcesses` | {'int': 2259} |
| `execDaemonWindowPssKb` | {'int': 2259} |
| `exitWatchPssKb` | {'int': 2259} |
| `kind` | {'str': 2259} |
| `memoryTuning` | {'bool': 2259} |
| `memoryWatchPssKb` | {'int': 2259} |
| `picomPssKb` | {'int': 2259} |
| `playwrightServerPssKb` | {'int': 2259} |
| `playwrightWorkerPssKb` | {'int': 2259} |
| `sandHostPssKb` | {'int': 2259} |
| `sessionSyncPssKb` | {'int': 2259} |
| `storeFusePssKb` | {'int': 2259} |
| `supervisorPssKb` | {'int': 2259} |
| `systemdJournaldPssKb` | {'int': 2259} |
| `systemdOtherPssKb` | {'int': 2259} |
| `trustAnchorsPssKb` | {'int': 2259} |
| `uaGovernorPssKb` | {'int': 2259} |
| `unrecognizedNodeProcesses` | {'int': 2259} |
| `unrecognizedNodePssKb` | {'int': 2259} |
| `unrecognizedOtherPssKb` | {'int': 2259} |
| `webBotAuthPssKb` | {'int': 2259} |
| `websockifyPssKb` | {'int': 2259} |
| `windowRouterPssKb` | {'int': 2259} |
| `x11vncPssKb` | {'int': 2259} |
| `xfcePanelPssKb` | {'int': 2259} |
| `xfwm4PssKb` | {'int': 2259} |
| `xvfbPssKb` | {'int': 2259} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 447} |
| `kind` | {'str': 447} |
| `source` | {'str': 447} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2259 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
