# sandbox_telemetry_parse — 2026-12-29 17:22:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1808605 lines=2578
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1167 |
| `process_role_sample` | 1167 |
| `store_fuse_start` | 236 |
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
| `chromeBrowserPssKb` | {'int': 1167} |
| `chromeGpuPssKb` | {'int': 1167} |
| `chromeOtherPssKb` | {'int': 1167} |
| `chromeProcesses` | {'int': 1167} |
| `chromeProfiles` | {'int': 1167} |
| `chromeRendererMaxPssKb` | {'int': 1167} |
| `chromeRendererPssKb` | {'int': 1167} |
| `chromeRenderers` | {'int': 1167} |
| `chromeTabs` | {'int': 1167} |
| `chromeTabsProbedProfiles` | {'int': 1167} |
| `chromeUtilityPssKb` | {'int': 1167} |
| `desktopPssKb` | {'int': 1167} |
| `hostPssKb` | {'int': 1167} |
| `initMode` | {'str': 1167} |
| `kind` | {'str': 1167} |
| `memAvailableKb` | {'int': 1167} |
| `memTotalKb` | {'int': 1167} |
| `memoryTuning` | {'bool': 1167} |
| `otherPssKb` | {'int': 1167} |
| `processes` | {'int': 1167} |
| `pssFallbackProcesses` | {'int': 1167} |
| `pssShmemKb` | {'int': 1167} |
| `shmemKb` | {'int': 1167} |
| `systemdProcesses` | {'int': 1167} |
| `systemdPssKb` | {'int': 1167} |
| `tmpfsDevShmKb` | {'int': 1167} |
| `tmpfsOtherKb` | {'int': 1167} |
| `tmpfsRunKb` | {'int': 1167} |
| `tmpfsRunUserKb` | {'int': 1167} |
| `tmpfsTailnetKb` | {'int': 1167} |
| `tmpfsTotalUsedKb` | {'int': 1167} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1167} |
| `boundedLogPssKb` | {'int': 1167} |
| `boxNodeOtherPssKb` | {'int': 1167} |
| `boxSystemPssKb` | {'int': 1167} |
| `cookiePersistPssKb` | {'int': 1167} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1167} |
| `desktopOtherPssKb` | {'int': 1167} |
| `egressTunnelPssKb` | {'int': 1167} |
| `execDaemonPrimaryPssKb` | {'int': 1167} |
| `execDaemonWindowProcesses` | {'int': 1167} |
| `execDaemonWindowPssKb` | {'int': 1167} |
| `exitWatchPssKb` | {'int': 1167} |
| `kind` | {'str': 1167} |
| `memoryTuning` | {'bool': 1167} |
| `memoryWatchPssKb` | {'int': 1167} |
| `picomPssKb` | {'int': 1167} |
| `playwrightServerPssKb` | {'int': 1167} |
| `playwrightWorkerPssKb` | {'int': 1167} |
| `sandHostPssKb` | {'int': 1167} |
| `sessionSyncPssKb` | {'int': 1167} |
| `storeFusePssKb` | {'int': 1167} |
| `supervisorPssKb` | {'int': 1167} |
| `systemdJournaldPssKb` | {'int': 1167} |
| `systemdOtherPssKb` | {'int': 1167} |
| `trustAnchorsPssKb` | {'int': 1167} |
| `uaGovernorPssKb` | {'int': 1167} |
| `unrecognizedNodeProcesses` | {'int': 1167} |
| `unrecognizedNodePssKb` | {'int': 1167} |
| `unrecognizedOtherPssKb` | {'int': 1167} |
| `webBotAuthPssKb` | {'int': 1167} |
| `websockifyPssKb` | {'int': 1167} |
| `windowRouterPssKb` | {'int': 1167} |
| `x11vncPssKb` | {'int': 1167} |
| `xfcePanelPssKb` | {'int': 1167} |
| `xfwm4PssKb` | {'int': 1167} |
| `xvfbPssKb` | {'int': 1167} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 236} |
| `kind` | {'str': 236} |
| `source` | {'str': 236} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1167 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
