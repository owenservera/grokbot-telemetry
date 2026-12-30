# sandbox_telemetry_parse — 2026-12-30 23:10:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3789976 lines=5389
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2446 |
| `process_role_sample` | 2446 |
| `store_fuse_start` | 485 |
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
| `chromeBrowserPssKb` | {'int': 2446} |
| `chromeGpuPssKb` | {'int': 2446} |
| `chromeOtherPssKb` | {'int': 2446} |
| `chromeProcesses` | {'int': 2446} |
| `chromeProfiles` | {'int': 2446} |
| `chromeRendererMaxPssKb` | {'int': 2446} |
| `chromeRendererPssKb` | {'int': 2446} |
| `chromeRenderers` | {'int': 2446} |
| `chromeTabs` | {'int': 2446} |
| `chromeTabsProbedProfiles` | {'int': 2446} |
| `chromeUtilityPssKb` | {'int': 2446} |
| `desktopPssKb` | {'int': 2446} |
| `hostPssKb` | {'int': 2446} |
| `initMode` | {'str': 2446} |
| `kind` | {'str': 2446} |
| `memAvailableKb` | {'int': 2446} |
| `memTotalKb` | {'int': 2446} |
| `memoryTuning` | {'bool': 2446} |
| `otherPssKb` | {'int': 2446} |
| `processes` | {'int': 2446} |
| `pssFallbackProcesses` | {'int': 2446} |
| `pssShmemKb` | {'int': 2446} |
| `shmemKb` | {'int': 2446} |
| `systemdProcesses` | {'int': 2446} |
| `systemdPssKb` | {'int': 2446} |
| `tmpfsDevShmKb` | {'int': 2446} |
| `tmpfsOtherKb` | {'int': 2446} |
| `tmpfsRunKb` | {'int': 2446} |
| `tmpfsRunUserKb` | {'int': 2446} |
| `tmpfsTailnetKb` | {'int': 2446} |
| `tmpfsTotalUsedKb` | {'int': 2446} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2446} |
| `boundedLogPssKb` | {'int': 2446} |
| `boxNodeOtherPssKb` | {'int': 2446} |
| `boxSystemPssKb` | {'int': 2446} |
| `cookiePersistPssKb` | {'int': 2446} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2446} |
| `desktopOtherPssKb` | {'int': 2446} |
| `egressTunnelPssKb` | {'int': 2446} |
| `execDaemonPrimaryPssKb` | {'int': 2446} |
| `execDaemonWindowProcesses` | {'int': 2446} |
| `execDaemonWindowPssKb` | {'int': 2446} |
| `exitWatchPssKb` | {'int': 2446} |
| `kind` | {'str': 2446} |
| `memoryTuning` | {'bool': 2446} |
| `memoryWatchPssKb` | {'int': 2446} |
| `picomPssKb` | {'int': 2446} |
| `playwrightServerPssKb` | {'int': 2446} |
| `playwrightWorkerPssKb` | {'int': 2446} |
| `sandHostPssKb` | {'int': 2446} |
| `sessionSyncPssKb` | {'int': 2446} |
| `storeFusePssKb` | {'int': 2446} |
| `supervisorPssKb` | {'int': 2446} |
| `systemdJournaldPssKb` | {'int': 2446} |
| `systemdOtherPssKb` | {'int': 2446} |
| `trustAnchorsPssKb` | {'int': 2446} |
| `uaGovernorPssKb` | {'int': 2446} |
| `unrecognizedNodeProcesses` | {'int': 2446} |
| `unrecognizedNodePssKb` | {'int': 2446} |
| `unrecognizedOtherPssKb` | {'int': 2446} |
| `webBotAuthPssKb` | {'int': 2446} |
| `websockifyPssKb` | {'int': 2446} |
| `windowRouterPssKb` | {'int': 2446} |
| `x11vncPssKb` | {'int': 2446} |
| `xfcePanelPssKb` | {'int': 2446} |
| `xfwm4PssKb` | {'int': 2446} |
| `xvfbPssKb` | {'int': 2446} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 485} |
| `kind` | {'str': 485} |
| `source` | {'str': 485} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2446 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
