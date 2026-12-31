# sandbox_telemetry_parse — 2026-12-31 04:50:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4154437 lines=5912
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2681 |
| `process_role_sample` | 2681 |
| `store_fuse_start` | 538 |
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
| `chromeBrowserPssKb` | {'int': 2681} |
| `chromeGpuPssKb` | {'int': 2681} |
| `chromeOtherPssKb` | {'int': 2681} |
| `chromeProcesses` | {'int': 2681} |
| `chromeProfiles` | {'int': 2681} |
| `chromeRendererMaxPssKb` | {'int': 2681} |
| `chromeRendererPssKb` | {'int': 2681} |
| `chromeRenderers` | {'int': 2681} |
| `chromeTabs` | {'int': 2681} |
| `chromeTabsProbedProfiles` | {'int': 2681} |
| `chromeUtilityPssKb` | {'int': 2681} |
| `desktopPssKb` | {'int': 2681} |
| `hostPssKb` | {'int': 2681} |
| `initMode` | {'str': 2681} |
| `kind` | {'str': 2681} |
| `memAvailableKb` | {'int': 2681} |
| `memTotalKb` | {'int': 2681} |
| `memoryTuning` | {'bool': 2681} |
| `otherPssKb` | {'int': 2681} |
| `processes` | {'int': 2681} |
| `pssFallbackProcesses` | {'int': 2681} |
| `pssShmemKb` | {'int': 2681} |
| `shmemKb` | {'int': 2681} |
| `systemdProcesses` | {'int': 2681} |
| `systemdPssKb` | {'int': 2681} |
| `tmpfsDevShmKb` | {'int': 2681} |
| `tmpfsOtherKb` | {'int': 2681} |
| `tmpfsRunKb` | {'int': 2681} |
| `tmpfsRunUserKb` | {'int': 2681} |
| `tmpfsTailnetKb` | {'int': 2681} |
| `tmpfsTotalUsedKb` | {'int': 2681} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2681} |
| `boundedLogPssKb` | {'int': 2681} |
| `boxNodeOtherPssKb` | {'int': 2681} |
| `boxSystemPssKb` | {'int': 2681} |
| `cookiePersistPssKb` | {'int': 2681} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2681} |
| `desktopOtherPssKb` | {'int': 2681} |
| `egressTunnelPssKb` | {'int': 2681} |
| `execDaemonPrimaryPssKb` | {'int': 2681} |
| `execDaemonWindowProcesses` | {'int': 2681} |
| `execDaemonWindowPssKb` | {'int': 2681} |
| `exitWatchPssKb` | {'int': 2681} |
| `kind` | {'str': 2681} |
| `memoryTuning` | {'bool': 2681} |
| `memoryWatchPssKb` | {'int': 2681} |
| `picomPssKb` | {'int': 2681} |
| `playwrightServerPssKb` | {'int': 2681} |
| `playwrightWorkerPssKb` | {'int': 2681} |
| `sandHostPssKb` | {'int': 2681} |
| `sessionSyncPssKb` | {'int': 2681} |
| `storeFusePssKb` | {'int': 2681} |
| `supervisorPssKb` | {'int': 2681} |
| `systemdJournaldPssKb` | {'int': 2681} |
| `systemdOtherPssKb` | {'int': 2681} |
| `trustAnchorsPssKb` | {'int': 2681} |
| `uaGovernorPssKb` | {'int': 2681} |
| `unrecognizedNodeProcesses` | {'int': 2681} |
| `unrecognizedNodePssKb` | {'int': 2681} |
| `unrecognizedOtherPssKb` | {'int': 2681} |
| `webBotAuthPssKb` | {'int': 2681} |
| `websockifyPssKb` | {'int': 2681} |
| `windowRouterPssKb` | {'int': 2681} |
| `x11vncPssKb` | {'int': 2681} |
| `xfcePanelPssKb` | {'int': 2681} |
| `xfwm4PssKb` | {'int': 2681} |
| `xvfbPssKb` | {'int': 2681} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 538} |
| `kind` | {'str': 538} |
| `source` | {'str': 538} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2681 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
