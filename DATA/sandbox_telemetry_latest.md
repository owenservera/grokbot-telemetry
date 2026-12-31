# sandbox_telemetry_parse — 2026-12-31 11:09:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4565029 lines=6495
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2946 |
| `process_role_sample` | 2946 |
| `store_fuse_start` | 591 |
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
| `chromeBrowserPssKb` | {'int': 2946} |
| `chromeGpuPssKb` | {'int': 2946} |
| `chromeOtherPssKb` | {'int': 2946} |
| `chromeProcesses` | {'int': 2946} |
| `chromeProfiles` | {'int': 2946} |
| `chromeRendererMaxPssKb` | {'int': 2946} |
| `chromeRendererPssKb` | {'int': 2946} |
| `chromeRenderers` | {'int': 2946} |
| `chromeTabs` | {'int': 2946} |
| `chromeTabsProbedProfiles` | {'int': 2946} |
| `chromeUtilityPssKb` | {'int': 2946} |
| `desktopPssKb` | {'int': 2946} |
| `hostPssKb` | {'int': 2946} |
| `initMode` | {'str': 2946} |
| `kind` | {'str': 2946} |
| `memAvailableKb` | {'int': 2946} |
| `memTotalKb` | {'int': 2946} |
| `memoryTuning` | {'bool': 2946} |
| `otherPssKb` | {'int': 2946} |
| `processes` | {'int': 2946} |
| `pssFallbackProcesses` | {'int': 2946} |
| `pssShmemKb` | {'int': 2946} |
| `shmemKb` | {'int': 2946} |
| `systemdProcesses` | {'int': 2946} |
| `systemdPssKb` | {'int': 2946} |
| `tmpfsDevShmKb` | {'int': 2946} |
| `tmpfsOtherKb` | {'int': 2946} |
| `tmpfsRunKb` | {'int': 2946} |
| `tmpfsRunUserKb` | {'int': 2946} |
| `tmpfsTailnetKb` | {'int': 2946} |
| `tmpfsTotalUsedKb` | {'int': 2946} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2946} |
| `boundedLogPssKb` | {'int': 2946} |
| `boxNodeOtherPssKb` | {'int': 2946} |
| `boxSystemPssKb` | {'int': 2946} |
| `cookiePersistPssKb` | {'int': 2946} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2946} |
| `desktopOtherPssKb` | {'int': 2946} |
| `egressTunnelPssKb` | {'int': 2946} |
| `execDaemonPrimaryPssKb` | {'int': 2946} |
| `execDaemonWindowProcesses` | {'int': 2946} |
| `execDaemonWindowPssKb` | {'int': 2946} |
| `exitWatchPssKb` | {'int': 2946} |
| `kind` | {'str': 2946} |
| `memoryTuning` | {'bool': 2946} |
| `memoryWatchPssKb` | {'int': 2946} |
| `picomPssKb` | {'int': 2946} |
| `playwrightServerPssKb` | {'int': 2946} |
| `playwrightWorkerPssKb` | {'int': 2946} |
| `sandHostPssKb` | {'int': 2946} |
| `sessionSyncPssKb` | {'int': 2946} |
| `storeFusePssKb` | {'int': 2946} |
| `supervisorPssKb` | {'int': 2946} |
| `systemdJournaldPssKb` | {'int': 2946} |
| `systemdOtherPssKb` | {'int': 2946} |
| `trustAnchorsPssKb` | {'int': 2946} |
| `uaGovernorPssKb` | {'int': 2946} |
| `unrecognizedNodeProcesses` | {'int': 2946} |
| `unrecognizedNodePssKb` | {'int': 2946} |
| `unrecognizedOtherPssKb` | {'int': 2946} |
| `webBotAuthPssKb` | {'int': 2946} |
| `websockifyPssKb` | {'int': 2946} |
| `windowRouterPssKb` | {'int': 2946} |
| `x11vncPssKb` | {'int': 2946} |
| `xfcePanelPssKb` | {'int': 2946} |
| `xfwm4PssKb` | {'int': 2946} |
| `xvfbPssKb` | {'int': 2946} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 591} |
| `kind` | {'str': 591} |
| `source` | {'str': 591} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2946 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
