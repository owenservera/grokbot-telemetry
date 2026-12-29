# sandbox_telemetry_parse — 2026-12-29 05:55:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1056176 lines=1511
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 681 |
| `process_role_sample` | 681 |
| `store_fuse_start` | 141 |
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
| `chromeBrowserPssKb` | {'int': 681} |
| `chromeGpuPssKb` | {'int': 681} |
| `chromeOtherPssKb` | {'int': 681} |
| `chromeProcesses` | {'int': 681} |
| `chromeProfiles` | {'int': 681} |
| `chromeRendererMaxPssKb` | {'int': 681} |
| `chromeRendererPssKb` | {'int': 681} |
| `chromeRenderers` | {'int': 681} |
| `chromeTabs` | {'int': 681} |
| `chromeTabsProbedProfiles` | {'int': 681} |
| `chromeUtilityPssKb` | {'int': 681} |
| `desktopPssKb` | {'int': 681} |
| `hostPssKb` | {'int': 681} |
| `initMode` | {'str': 681} |
| `kind` | {'str': 681} |
| `memAvailableKb` | {'int': 681} |
| `memTotalKb` | {'int': 681} |
| `memoryTuning` | {'bool': 681} |
| `otherPssKb` | {'int': 681} |
| `processes` | {'int': 681} |
| `pssFallbackProcesses` | {'int': 681} |
| `pssShmemKb` | {'int': 681} |
| `shmemKb` | {'int': 681} |
| `systemdProcesses` | {'int': 681} |
| `systemdPssKb` | {'int': 681} |
| `tmpfsDevShmKb` | {'int': 681} |
| `tmpfsOtherKb` | {'int': 681} |
| `tmpfsRunKb` | {'int': 681} |
| `tmpfsRunUserKb` | {'int': 681} |
| `tmpfsTailnetKb` | {'int': 681} |
| `tmpfsTotalUsedKb` | {'int': 681} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 681} |
| `boundedLogPssKb` | {'int': 681} |
| `boxNodeOtherPssKb` | {'int': 681} |
| `boxSystemPssKb` | {'int': 681} |
| `cookiePersistPssKb` | {'int': 681} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 681} |
| `desktopOtherPssKb` | {'int': 681} |
| `egressTunnelPssKb` | {'int': 681} |
| `execDaemonPrimaryPssKb` | {'int': 681} |
| `execDaemonWindowProcesses` | {'int': 681} |
| `execDaemonWindowPssKb` | {'int': 681} |
| `exitWatchPssKb` | {'int': 681} |
| `kind` | {'str': 681} |
| `memoryTuning` | {'bool': 681} |
| `memoryWatchPssKb` | {'int': 681} |
| `picomPssKb` | {'int': 681} |
| `playwrightServerPssKb` | {'int': 681} |
| `playwrightWorkerPssKb` | {'int': 681} |
| `sandHostPssKb` | {'int': 681} |
| `sessionSyncPssKb` | {'int': 681} |
| `storeFusePssKb` | {'int': 681} |
| `supervisorPssKb` | {'int': 681} |
| `systemdJournaldPssKb` | {'int': 681} |
| `systemdOtherPssKb` | {'int': 681} |
| `trustAnchorsPssKb` | {'int': 681} |
| `uaGovernorPssKb` | {'int': 681} |
| `unrecognizedNodeProcesses` | {'int': 681} |
| `unrecognizedNodePssKb` | {'int': 681} |
| `unrecognizedOtherPssKb` | {'int': 681} |
| `webBotAuthPssKb` | {'int': 681} |
| `websockifyPssKb` | {'int': 681} |
| `windowRouterPssKb` | {'int': 681} |
| `x11vncPssKb` | {'int': 681} |
| `xfcePanelPssKb` | {'int': 681} |
| `xfwm4PssKb` | {'int': 681} |
| `xvfbPssKb` | {'int': 681} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 141} |
| `kind` | {'str': 141} |
| `source` | {'str': 141} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=681 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
