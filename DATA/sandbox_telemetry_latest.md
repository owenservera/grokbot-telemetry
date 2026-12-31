# sandbox_telemetry_parse — 2026-12-31 03:16:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4049149 lines=5763
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2613 |
| `process_role_sample` | 2613 |
| `store_fuse_start` | 525 |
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
| `chromeBrowserPssKb` | {'int': 2613} |
| `chromeGpuPssKb` | {'int': 2613} |
| `chromeOtherPssKb` | {'int': 2613} |
| `chromeProcesses` | {'int': 2613} |
| `chromeProfiles` | {'int': 2613} |
| `chromeRendererMaxPssKb` | {'int': 2613} |
| `chromeRendererPssKb` | {'int': 2613} |
| `chromeRenderers` | {'int': 2613} |
| `chromeTabs` | {'int': 2613} |
| `chromeTabsProbedProfiles` | {'int': 2613} |
| `chromeUtilityPssKb` | {'int': 2613} |
| `desktopPssKb` | {'int': 2613} |
| `hostPssKb` | {'int': 2613} |
| `initMode` | {'str': 2613} |
| `kind` | {'str': 2613} |
| `memAvailableKb` | {'int': 2613} |
| `memTotalKb` | {'int': 2613} |
| `memoryTuning` | {'bool': 2613} |
| `otherPssKb` | {'int': 2613} |
| `processes` | {'int': 2613} |
| `pssFallbackProcesses` | {'int': 2613} |
| `pssShmemKb` | {'int': 2613} |
| `shmemKb` | {'int': 2613} |
| `systemdProcesses` | {'int': 2613} |
| `systemdPssKb` | {'int': 2613} |
| `tmpfsDevShmKb` | {'int': 2613} |
| `tmpfsOtherKb` | {'int': 2613} |
| `tmpfsRunKb` | {'int': 2613} |
| `tmpfsRunUserKb` | {'int': 2613} |
| `tmpfsTailnetKb` | {'int': 2613} |
| `tmpfsTotalUsedKb` | {'int': 2613} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2613} |
| `boundedLogPssKb` | {'int': 2613} |
| `boxNodeOtherPssKb` | {'int': 2613} |
| `boxSystemPssKb` | {'int': 2613} |
| `cookiePersistPssKb` | {'int': 2613} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2613} |
| `desktopOtherPssKb` | {'int': 2613} |
| `egressTunnelPssKb` | {'int': 2613} |
| `execDaemonPrimaryPssKb` | {'int': 2613} |
| `execDaemonWindowProcesses` | {'int': 2613} |
| `execDaemonWindowPssKb` | {'int': 2613} |
| `exitWatchPssKb` | {'int': 2613} |
| `kind` | {'str': 2613} |
| `memoryTuning` | {'bool': 2613} |
| `memoryWatchPssKb` | {'int': 2613} |
| `picomPssKb` | {'int': 2613} |
| `playwrightServerPssKb` | {'int': 2613} |
| `playwrightWorkerPssKb` | {'int': 2613} |
| `sandHostPssKb` | {'int': 2613} |
| `sessionSyncPssKb` | {'int': 2613} |
| `storeFusePssKb` | {'int': 2613} |
| `supervisorPssKb` | {'int': 2613} |
| `systemdJournaldPssKb` | {'int': 2613} |
| `systemdOtherPssKb` | {'int': 2613} |
| `trustAnchorsPssKb` | {'int': 2613} |
| `uaGovernorPssKb` | {'int': 2613} |
| `unrecognizedNodeProcesses` | {'int': 2613} |
| `unrecognizedNodePssKb` | {'int': 2613} |
| `unrecognizedOtherPssKb` | {'int': 2613} |
| `webBotAuthPssKb` | {'int': 2613} |
| `websockifyPssKb` | {'int': 2613} |
| `windowRouterPssKb` | {'int': 2613} |
| `x11vncPssKb` | {'int': 2613} |
| `xfcePanelPssKb` | {'int': 2613} |
| `xfwm4PssKb` | {'int': 2613} |
| `xvfbPssKb` | {'int': 2613} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 525} |
| `kind` | {'str': 525} |
| `source` | {'str': 525} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2613 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
