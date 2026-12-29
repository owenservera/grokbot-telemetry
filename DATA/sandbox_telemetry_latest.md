# sandbox_telemetry_parse — 2026-12-29 13:44:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1567083 lines=2235
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1011 |
| `process_role_sample` | 1011 |
| `store_fuse_start` | 205 |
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
| `chromeBrowserPssKb` | {'int': 1011} |
| `chromeGpuPssKb` | {'int': 1011} |
| `chromeOtherPssKb` | {'int': 1011} |
| `chromeProcesses` | {'int': 1011} |
| `chromeProfiles` | {'int': 1011} |
| `chromeRendererMaxPssKb` | {'int': 1011} |
| `chromeRendererPssKb` | {'int': 1011} |
| `chromeRenderers` | {'int': 1011} |
| `chromeTabs` | {'int': 1011} |
| `chromeTabsProbedProfiles` | {'int': 1011} |
| `chromeUtilityPssKb` | {'int': 1011} |
| `desktopPssKb` | {'int': 1011} |
| `hostPssKb` | {'int': 1011} |
| `initMode` | {'str': 1011} |
| `kind` | {'str': 1011} |
| `memAvailableKb` | {'int': 1011} |
| `memTotalKb` | {'int': 1011} |
| `memoryTuning` | {'bool': 1011} |
| `otherPssKb` | {'int': 1011} |
| `processes` | {'int': 1011} |
| `pssFallbackProcesses` | {'int': 1011} |
| `pssShmemKb` | {'int': 1011} |
| `shmemKb` | {'int': 1011} |
| `systemdProcesses` | {'int': 1011} |
| `systemdPssKb` | {'int': 1011} |
| `tmpfsDevShmKb` | {'int': 1011} |
| `tmpfsOtherKb` | {'int': 1011} |
| `tmpfsRunKb` | {'int': 1011} |
| `tmpfsRunUserKb` | {'int': 1011} |
| `tmpfsTailnetKb` | {'int': 1011} |
| `tmpfsTotalUsedKb` | {'int': 1011} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1011} |
| `boundedLogPssKb` | {'int': 1011} |
| `boxNodeOtherPssKb` | {'int': 1011} |
| `boxSystemPssKb` | {'int': 1011} |
| `cookiePersistPssKb` | {'int': 1011} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1011} |
| `desktopOtherPssKb` | {'int': 1011} |
| `egressTunnelPssKb` | {'int': 1011} |
| `execDaemonPrimaryPssKb` | {'int': 1011} |
| `execDaemonWindowProcesses` | {'int': 1011} |
| `execDaemonWindowPssKb` | {'int': 1011} |
| `exitWatchPssKb` | {'int': 1011} |
| `kind` | {'str': 1011} |
| `memoryTuning` | {'bool': 1011} |
| `memoryWatchPssKb` | {'int': 1011} |
| `picomPssKb` | {'int': 1011} |
| `playwrightServerPssKb` | {'int': 1011} |
| `playwrightWorkerPssKb` | {'int': 1011} |
| `sandHostPssKb` | {'int': 1011} |
| `sessionSyncPssKb` | {'int': 1011} |
| `storeFusePssKb` | {'int': 1011} |
| `supervisorPssKb` | {'int': 1011} |
| `systemdJournaldPssKb` | {'int': 1011} |
| `systemdOtherPssKb` | {'int': 1011} |
| `trustAnchorsPssKb` | {'int': 1011} |
| `uaGovernorPssKb` | {'int': 1011} |
| `unrecognizedNodeProcesses` | {'int': 1011} |
| `unrecognizedNodePssKb` | {'int': 1011} |
| `unrecognizedOtherPssKb` | {'int': 1011} |
| `webBotAuthPssKb` | {'int': 1011} |
| `websockifyPssKb` | {'int': 1011} |
| `windowRouterPssKb` | {'int': 1011} |
| `x11vncPssKb` | {'int': 1011} |
| `xfcePanelPssKb` | {'int': 1011} |
| `xfwm4PssKb` | {'int': 1011} |
| `xvfbPssKb` | {'int': 1011} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 205} |
| `kind` | {'str': 205} |
| `source` | {'str': 205} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1011 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
