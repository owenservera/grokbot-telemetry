# sandbox_telemetry_parse — 2026-12-29 16:59:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1788362 lines=2548
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1154 |
| `process_role_sample` | 1154 |
| `store_fuse_start` | 232 |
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
| `chromeBrowserPssKb` | {'int': 1154} |
| `chromeGpuPssKb` | {'int': 1154} |
| `chromeOtherPssKb` | {'int': 1154} |
| `chromeProcesses` | {'int': 1154} |
| `chromeProfiles` | {'int': 1154} |
| `chromeRendererMaxPssKb` | {'int': 1154} |
| `chromeRendererPssKb` | {'int': 1154} |
| `chromeRenderers` | {'int': 1154} |
| `chromeTabs` | {'int': 1154} |
| `chromeTabsProbedProfiles` | {'int': 1154} |
| `chromeUtilityPssKb` | {'int': 1154} |
| `desktopPssKb` | {'int': 1154} |
| `hostPssKb` | {'int': 1154} |
| `initMode` | {'str': 1154} |
| `kind` | {'str': 1154} |
| `memAvailableKb` | {'int': 1154} |
| `memTotalKb` | {'int': 1154} |
| `memoryTuning` | {'bool': 1154} |
| `otherPssKb` | {'int': 1154} |
| `processes` | {'int': 1154} |
| `pssFallbackProcesses` | {'int': 1154} |
| `pssShmemKb` | {'int': 1154} |
| `shmemKb` | {'int': 1154} |
| `systemdProcesses` | {'int': 1154} |
| `systemdPssKb` | {'int': 1154} |
| `tmpfsDevShmKb` | {'int': 1154} |
| `tmpfsOtherKb` | {'int': 1154} |
| `tmpfsRunKb` | {'int': 1154} |
| `tmpfsRunUserKb` | {'int': 1154} |
| `tmpfsTailnetKb` | {'int': 1154} |
| `tmpfsTotalUsedKb` | {'int': 1154} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1154} |
| `boundedLogPssKb` | {'int': 1154} |
| `boxNodeOtherPssKb` | {'int': 1154} |
| `boxSystemPssKb` | {'int': 1154} |
| `cookiePersistPssKb` | {'int': 1154} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1154} |
| `desktopOtherPssKb` | {'int': 1154} |
| `egressTunnelPssKb` | {'int': 1154} |
| `execDaemonPrimaryPssKb` | {'int': 1154} |
| `execDaemonWindowProcesses` | {'int': 1154} |
| `execDaemonWindowPssKb` | {'int': 1154} |
| `exitWatchPssKb` | {'int': 1154} |
| `kind` | {'str': 1154} |
| `memoryTuning` | {'bool': 1154} |
| `memoryWatchPssKb` | {'int': 1154} |
| `picomPssKb` | {'int': 1154} |
| `playwrightServerPssKb` | {'int': 1154} |
| `playwrightWorkerPssKb` | {'int': 1154} |
| `sandHostPssKb` | {'int': 1154} |
| `sessionSyncPssKb` | {'int': 1154} |
| `storeFusePssKb` | {'int': 1154} |
| `supervisorPssKb` | {'int': 1154} |
| `systemdJournaldPssKb` | {'int': 1154} |
| `systemdOtherPssKb` | {'int': 1154} |
| `trustAnchorsPssKb` | {'int': 1154} |
| `uaGovernorPssKb` | {'int': 1154} |
| `unrecognizedNodeProcesses` | {'int': 1154} |
| `unrecognizedNodePssKb` | {'int': 1154} |
| `unrecognizedOtherPssKb` | {'int': 1154} |
| `webBotAuthPssKb` | {'int': 1154} |
| `websockifyPssKb` | {'int': 1154} |
| `windowRouterPssKb` | {'int': 1154} |
| `x11vncPssKb` | {'int': 1154} |
| `xfcePanelPssKb` | {'int': 1154} |
| `xfwm4PssKb` | {'int': 1154} |
| `xvfbPssKb` | {'int': 1154} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 232} |
| `kind` | {'str': 232} |
| `source` | {'str': 232} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1154 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
