# sandbox_telemetry_parse — 2026-12-30 18:23:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3473463 lines=4935
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2242 |
| `process_role_sample` | 2242 |
| `store_fuse_start` | 443 |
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
| `chromeBrowserPssKb` | {'int': 2242} |
| `chromeGpuPssKb` | {'int': 2242} |
| `chromeOtherPssKb` | {'int': 2242} |
| `chromeProcesses` | {'int': 2242} |
| `chromeProfiles` | {'int': 2242} |
| `chromeRendererMaxPssKb` | {'int': 2242} |
| `chromeRendererPssKb` | {'int': 2242} |
| `chromeRenderers` | {'int': 2242} |
| `chromeTabs` | {'int': 2242} |
| `chromeTabsProbedProfiles` | {'int': 2242} |
| `chromeUtilityPssKb` | {'int': 2242} |
| `desktopPssKb` | {'int': 2242} |
| `hostPssKb` | {'int': 2242} |
| `initMode` | {'str': 2242} |
| `kind` | {'str': 2242} |
| `memAvailableKb` | {'int': 2242} |
| `memTotalKb` | {'int': 2242} |
| `memoryTuning` | {'bool': 2242} |
| `otherPssKb` | {'int': 2242} |
| `processes` | {'int': 2242} |
| `pssFallbackProcesses` | {'int': 2242} |
| `pssShmemKb` | {'int': 2242} |
| `shmemKb` | {'int': 2242} |
| `systemdProcesses` | {'int': 2242} |
| `systemdPssKb` | {'int': 2242} |
| `tmpfsDevShmKb` | {'int': 2242} |
| `tmpfsOtherKb` | {'int': 2242} |
| `tmpfsRunKb` | {'int': 2242} |
| `tmpfsRunUserKb` | {'int': 2242} |
| `tmpfsTailnetKb` | {'int': 2242} |
| `tmpfsTotalUsedKb` | {'int': 2242} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2242} |
| `boundedLogPssKb` | {'int': 2242} |
| `boxNodeOtherPssKb` | {'int': 2242} |
| `boxSystemPssKb` | {'int': 2242} |
| `cookiePersistPssKb` | {'int': 2242} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2242} |
| `desktopOtherPssKb` | {'int': 2242} |
| `egressTunnelPssKb` | {'int': 2242} |
| `execDaemonPrimaryPssKb` | {'int': 2242} |
| `execDaemonWindowProcesses` | {'int': 2242} |
| `execDaemonWindowPssKb` | {'int': 2242} |
| `exitWatchPssKb` | {'int': 2242} |
| `kind` | {'str': 2242} |
| `memoryTuning` | {'bool': 2242} |
| `memoryWatchPssKb` | {'int': 2242} |
| `picomPssKb` | {'int': 2242} |
| `playwrightServerPssKb` | {'int': 2242} |
| `playwrightWorkerPssKb` | {'int': 2242} |
| `sandHostPssKb` | {'int': 2242} |
| `sessionSyncPssKb` | {'int': 2242} |
| `storeFusePssKb` | {'int': 2242} |
| `supervisorPssKb` | {'int': 2242} |
| `systemdJournaldPssKb` | {'int': 2242} |
| `systemdOtherPssKb` | {'int': 2242} |
| `trustAnchorsPssKb` | {'int': 2242} |
| `uaGovernorPssKb` | {'int': 2242} |
| `unrecognizedNodeProcesses` | {'int': 2242} |
| `unrecognizedNodePssKb` | {'int': 2242} |
| `unrecognizedOtherPssKb` | {'int': 2242} |
| `webBotAuthPssKb` | {'int': 2242} |
| `websockifyPssKb` | {'int': 2242} |
| `windowRouterPssKb` | {'int': 2242} |
| `x11vncPssKb` | {'int': 2242} |
| `xfcePanelPssKb` | {'int': 2242} |
| `xfwm4PssKb` | {'int': 2242} |
| `xvfbPssKb` | {'int': 2242} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 443} |
| `kind` | {'str': 443} |
| `source` | {'str': 443} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2242 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
