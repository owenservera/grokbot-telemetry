# sandbox_telemetry_parse — 2026-12-31 05:07:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4168470 lines=5933
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2690 |
| `process_role_sample` | 2690 |
| `store_fuse_start` | 541 |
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
| `chromeBrowserPssKb` | {'int': 2690} |
| `chromeGpuPssKb` | {'int': 2690} |
| `chromeOtherPssKb` | {'int': 2690} |
| `chromeProcesses` | {'int': 2690} |
| `chromeProfiles` | {'int': 2690} |
| `chromeRendererMaxPssKb` | {'int': 2690} |
| `chromeRendererPssKb` | {'int': 2690} |
| `chromeRenderers` | {'int': 2690} |
| `chromeTabs` | {'int': 2690} |
| `chromeTabsProbedProfiles` | {'int': 2690} |
| `chromeUtilityPssKb` | {'int': 2690} |
| `desktopPssKb` | {'int': 2690} |
| `hostPssKb` | {'int': 2690} |
| `initMode` | {'str': 2690} |
| `kind` | {'str': 2690} |
| `memAvailableKb` | {'int': 2690} |
| `memTotalKb` | {'int': 2690} |
| `memoryTuning` | {'bool': 2690} |
| `otherPssKb` | {'int': 2690} |
| `processes` | {'int': 2690} |
| `pssFallbackProcesses` | {'int': 2690} |
| `pssShmemKb` | {'int': 2690} |
| `shmemKb` | {'int': 2690} |
| `systemdProcesses` | {'int': 2690} |
| `systemdPssKb` | {'int': 2690} |
| `tmpfsDevShmKb` | {'int': 2690} |
| `tmpfsOtherKb` | {'int': 2690} |
| `tmpfsRunKb` | {'int': 2690} |
| `tmpfsRunUserKb` | {'int': 2690} |
| `tmpfsTailnetKb` | {'int': 2690} |
| `tmpfsTotalUsedKb` | {'int': 2690} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2690} |
| `boundedLogPssKb` | {'int': 2690} |
| `boxNodeOtherPssKb` | {'int': 2690} |
| `boxSystemPssKb` | {'int': 2690} |
| `cookiePersistPssKb` | {'int': 2690} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2690} |
| `desktopOtherPssKb` | {'int': 2690} |
| `egressTunnelPssKb` | {'int': 2690} |
| `execDaemonPrimaryPssKb` | {'int': 2690} |
| `execDaemonWindowProcesses` | {'int': 2690} |
| `execDaemonWindowPssKb` | {'int': 2690} |
| `exitWatchPssKb` | {'int': 2690} |
| `kind` | {'str': 2690} |
| `memoryTuning` | {'bool': 2690} |
| `memoryWatchPssKb` | {'int': 2690} |
| `picomPssKb` | {'int': 2690} |
| `playwrightServerPssKb` | {'int': 2690} |
| `playwrightWorkerPssKb` | {'int': 2690} |
| `sandHostPssKb` | {'int': 2690} |
| `sessionSyncPssKb` | {'int': 2690} |
| `storeFusePssKb` | {'int': 2690} |
| `supervisorPssKb` | {'int': 2690} |
| `systemdJournaldPssKb` | {'int': 2690} |
| `systemdOtherPssKb` | {'int': 2690} |
| `trustAnchorsPssKb` | {'int': 2690} |
| `uaGovernorPssKb` | {'int': 2690} |
| `unrecognizedNodeProcesses` | {'int': 2690} |
| `unrecognizedNodePssKb` | {'int': 2690} |
| `unrecognizedOtherPssKb` | {'int': 2690} |
| `webBotAuthPssKb` | {'int': 2690} |
| `websockifyPssKb` | {'int': 2690} |
| `windowRouterPssKb` | {'int': 2690} |
| `x11vncPssKb` | {'int': 2690} |
| `xfcePanelPssKb` | {'int': 2690} |
| `xfwm4PssKb` | {'int': 2690} |
| `xvfbPssKb` | {'int': 2690} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 541} |
| `kind` | {'str': 541} |
| `source` | {'str': 541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2690 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
