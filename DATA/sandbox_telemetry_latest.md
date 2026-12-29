# sandbox_telemetry_parse — 2026-12-29 13:28:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1553055 lines=2214
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1002 |
| `process_role_sample` | 1002 |
| `store_fuse_start` | 202 |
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
| `chromeBrowserPssKb` | {'int': 1002} |
| `chromeGpuPssKb` | {'int': 1002} |
| `chromeOtherPssKb` | {'int': 1002} |
| `chromeProcesses` | {'int': 1002} |
| `chromeProfiles` | {'int': 1002} |
| `chromeRendererMaxPssKb` | {'int': 1002} |
| `chromeRendererPssKb` | {'int': 1002} |
| `chromeRenderers` | {'int': 1002} |
| `chromeTabs` | {'int': 1002} |
| `chromeTabsProbedProfiles` | {'int': 1002} |
| `chromeUtilityPssKb` | {'int': 1002} |
| `desktopPssKb` | {'int': 1002} |
| `hostPssKb` | {'int': 1002} |
| `initMode` | {'str': 1002} |
| `kind` | {'str': 1002} |
| `memAvailableKb` | {'int': 1002} |
| `memTotalKb` | {'int': 1002} |
| `memoryTuning` | {'bool': 1002} |
| `otherPssKb` | {'int': 1002} |
| `processes` | {'int': 1002} |
| `pssFallbackProcesses` | {'int': 1002} |
| `pssShmemKb` | {'int': 1002} |
| `shmemKb` | {'int': 1002} |
| `systemdProcesses` | {'int': 1002} |
| `systemdPssKb` | {'int': 1002} |
| `tmpfsDevShmKb` | {'int': 1002} |
| `tmpfsOtherKb` | {'int': 1002} |
| `tmpfsRunKb` | {'int': 1002} |
| `tmpfsRunUserKb` | {'int': 1002} |
| `tmpfsTailnetKb` | {'int': 1002} |
| `tmpfsTotalUsedKb` | {'int': 1002} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1002} |
| `boundedLogPssKb` | {'int': 1002} |
| `boxNodeOtherPssKb` | {'int': 1002} |
| `boxSystemPssKb` | {'int': 1002} |
| `cookiePersistPssKb` | {'int': 1002} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1002} |
| `desktopOtherPssKb` | {'int': 1002} |
| `egressTunnelPssKb` | {'int': 1002} |
| `execDaemonPrimaryPssKb` | {'int': 1002} |
| `execDaemonWindowProcesses` | {'int': 1002} |
| `execDaemonWindowPssKb` | {'int': 1002} |
| `exitWatchPssKb` | {'int': 1002} |
| `kind` | {'str': 1002} |
| `memoryTuning` | {'bool': 1002} |
| `memoryWatchPssKb` | {'int': 1002} |
| `picomPssKb` | {'int': 1002} |
| `playwrightServerPssKb` | {'int': 1002} |
| `playwrightWorkerPssKb` | {'int': 1002} |
| `sandHostPssKb` | {'int': 1002} |
| `sessionSyncPssKb` | {'int': 1002} |
| `storeFusePssKb` | {'int': 1002} |
| `supervisorPssKb` | {'int': 1002} |
| `systemdJournaldPssKb` | {'int': 1002} |
| `systemdOtherPssKb` | {'int': 1002} |
| `trustAnchorsPssKb` | {'int': 1002} |
| `uaGovernorPssKb` | {'int': 1002} |
| `unrecognizedNodeProcesses` | {'int': 1002} |
| `unrecognizedNodePssKb` | {'int': 1002} |
| `unrecognizedOtherPssKb` | {'int': 1002} |
| `webBotAuthPssKb` | {'int': 1002} |
| `websockifyPssKb` | {'int': 1002} |
| `windowRouterPssKb` | {'int': 1002} |
| `x11vncPssKb` | {'int': 1002} |
| `xfcePanelPssKb` | {'int': 1002} |
| `xfwm4PssKb` | {'int': 1002} |
| `xvfbPssKb` | {'int': 1002} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 202} |
| `kind` | {'str': 202} |
| `source` | {'str': 202} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1002 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
