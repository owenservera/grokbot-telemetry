# sandbox_telemetry_parse — 2026-12-30 12:09:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3064210 lines=4350
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1978 |
| `process_role_sample` | 1978 |
| `store_fuse_start` | 386 |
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
| `chromeBrowserPssKb` | {'int': 1978} |
| `chromeGpuPssKb` | {'int': 1978} |
| `chromeOtherPssKb` | {'int': 1978} |
| `chromeProcesses` | {'int': 1978} |
| `chromeProfiles` | {'int': 1978} |
| `chromeRendererMaxPssKb` | {'int': 1978} |
| `chromeRendererPssKb` | {'int': 1978} |
| `chromeRenderers` | {'int': 1978} |
| `chromeTabs` | {'int': 1978} |
| `chromeTabsProbedProfiles` | {'int': 1978} |
| `chromeUtilityPssKb` | {'int': 1978} |
| `desktopPssKb` | {'int': 1978} |
| `hostPssKb` | {'int': 1978} |
| `initMode` | {'str': 1978} |
| `kind` | {'str': 1978} |
| `memAvailableKb` | {'int': 1978} |
| `memTotalKb` | {'int': 1978} |
| `memoryTuning` | {'bool': 1978} |
| `otherPssKb` | {'int': 1978} |
| `processes` | {'int': 1978} |
| `pssFallbackProcesses` | {'int': 1978} |
| `pssShmemKb` | {'int': 1978} |
| `shmemKb` | {'int': 1978} |
| `systemdProcesses` | {'int': 1978} |
| `systemdPssKb` | {'int': 1978} |
| `tmpfsDevShmKb` | {'int': 1978} |
| `tmpfsOtherKb` | {'int': 1978} |
| `tmpfsRunKb` | {'int': 1978} |
| `tmpfsRunUserKb` | {'int': 1978} |
| `tmpfsTailnetKb` | {'int': 1978} |
| `tmpfsTotalUsedKb` | {'int': 1978} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1978} |
| `boundedLogPssKb` | {'int': 1978} |
| `boxNodeOtherPssKb` | {'int': 1978} |
| `boxSystemPssKb` | {'int': 1978} |
| `cookiePersistPssKb` | {'int': 1978} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1978} |
| `desktopOtherPssKb` | {'int': 1978} |
| `egressTunnelPssKb` | {'int': 1978} |
| `execDaemonPrimaryPssKb` | {'int': 1978} |
| `execDaemonWindowProcesses` | {'int': 1978} |
| `execDaemonWindowPssKb` | {'int': 1978} |
| `exitWatchPssKb` | {'int': 1978} |
| `kind` | {'str': 1978} |
| `memoryTuning` | {'bool': 1978} |
| `memoryWatchPssKb` | {'int': 1978} |
| `picomPssKb` | {'int': 1978} |
| `playwrightServerPssKb` | {'int': 1978} |
| `playwrightWorkerPssKb` | {'int': 1978} |
| `sandHostPssKb` | {'int': 1978} |
| `sessionSyncPssKb` | {'int': 1978} |
| `storeFusePssKb` | {'int': 1978} |
| `supervisorPssKb` | {'int': 1978} |
| `systemdJournaldPssKb` | {'int': 1978} |
| `systemdOtherPssKb` | {'int': 1978} |
| `trustAnchorsPssKb` | {'int': 1978} |
| `uaGovernorPssKb` | {'int': 1978} |
| `unrecognizedNodeProcesses` | {'int': 1978} |
| `unrecognizedNodePssKb` | {'int': 1978} |
| `unrecognizedOtherPssKb` | {'int': 1978} |
| `webBotAuthPssKb` | {'int': 1978} |
| `websockifyPssKb` | {'int': 1978} |
| `windowRouterPssKb` | {'int': 1978} |
| `x11vncPssKb` | {'int': 1978} |
| `xfcePanelPssKb` | {'int': 1978} |
| `xfwm4PssKb` | {'int': 1978} |
| `xvfbPssKb` | {'int': 1978} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 386} |
| `kind` | {'str': 386} |
| `source` | {'str': 386} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1978 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
