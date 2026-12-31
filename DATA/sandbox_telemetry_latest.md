# sandbox_telemetry_parse — 2026-12-31 17:32:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4979572 lines=7095
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3213 |
| `process_role_sample` | 3213 |
| `store_fuse_start` | 657 |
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
| `chromeBrowserPssKb` | {'int': 3213} |
| `chromeGpuPssKb` | {'int': 3213} |
| `chromeOtherPssKb` | {'int': 3213} |
| `chromeProcesses` | {'int': 3213} |
| `chromeProfiles` | {'int': 3213} |
| `chromeRendererMaxPssKb` | {'int': 3213} |
| `chromeRendererPssKb` | {'int': 3213} |
| `chromeRenderers` | {'int': 3213} |
| `chromeTabs` | {'int': 3213} |
| `chromeTabsProbedProfiles` | {'int': 3213} |
| `chromeUtilityPssKb` | {'int': 3213} |
| `desktopPssKb` | {'int': 3213} |
| `hostPssKb` | {'int': 3213} |
| `initMode` | {'str': 3213} |
| `kind` | {'str': 3213} |
| `memAvailableKb` | {'int': 3213} |
| `memTotalKb` | {'int': 3213} |
| `memoryTuning` | {'bool': 3213} |
| `otherPssKb` | {'int': 3213} |
| `processes` | {'int': 3213} |
| `pssFallbackProcesses` | {'int': 3213} |
| `pssShmemKb` | {'int': 3213} |
| `shmemKb` | {'int': 3213} |
| `systemdProcesses` | {'int': 3213} |
| `systemdPssKb` | {'int': 3213} |
| `tmpfsDevShmKb` | {'int': 3213} |
| `tmpfsOtherKb` | {'int': 3213} |
| `tmpfsRunKb` | {'int': 3213} |
| `tmpfsRunUserKb` | {'int': 3213} |
| `tmpfsTailnetKb` | {'int': 3213} |
| `tmpfsTotalUsedKb` | {'int': 3213} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3213} |
| `boundedLogPssKb` | {'int': 3213} |
| `boxNodeOtherPssKb` | {'int': 3213} |
| `boxSystemPssKb` | {'int': 3213} |
| `cookiePersistPssKb` | {'int': 3213} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3213} |
| `desktopOtherPssKb` | {'int': 3213} |
| `egressTunnelPssKb` | {'int': 3213} |
| `execDaemonPrimaryPssKb` | {'int': 3213} |
| `execDaemonWindowProcesses` | {'int': 3213} |
| `execDaemonWindowPssKb` | {'int': 3213} |
| `exitWatchPssKb` | {'int': 3213} |
| `kind` | {'str': 3213} |
| `memoryTuning` | {'bool': 3213} |
| `memoryWatchPssKb` | {'int': 3213} |
| `picomPssKb` | {'int': 3213} |
| `playwrightServerPssKb` | {'int': 3213} |
| `playwrightWorkerPssKb` | {'int': 3213} |
| `sandHostPssKb` | {'int': 3213} |
| `sessionSyncPssKb` | {'int': 3213} |
| `storeFusePssKb` | {'int': 3213} |
| `supervisorPssKb` | {'int': 3213} |
| `systemdJournaldPssKb` | {'int': 3213} |
| `systemdOtherPssKb` | {'int': 3213} |
| `trustAnchorsPssKb` | {'int': 3213} |
| `uaGovernorPssKb` | {'int': 3213} |
| `unrecognizedNodeProcesses` | {'int': 3213} |
| `unrecognizedNodePssKb` | {'int': 3213} |
| `unrecognizedOtherPssKb` | {'int': 3213} |
| `webBotAuthPssKb` | {'int': 3213} |
| `websockifyPssKb` | {'int': 3213} |
| `windowRouterPssKb` | {'int': 3213} |
| `x11vncPssKb` | {'int': 3213} |
| `xfcePanelPssKb` | {'int': 3213} |
| `xfwm4PssKb` | {'int': 3213} |
| `xvfbPssKb` | {'int': 3213} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 657} |
| `kind` | {'str': 657} |
| `source` | {'str': 657} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3213 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
