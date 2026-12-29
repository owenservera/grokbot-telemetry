# sandbox_telemetry_parse — 2026-12-29 08:59:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1254093 lines=1788
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 809 |
| `process_role_sample` | 809 |
| `store_fuse_start` | 162 |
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
| `chromeBrowserPssKb` | {'int': 809} |
| `chromeGpuPssKb` | {'int': 809} |
| `chromeOtherPssKb` | {'int': 809} |
| `chromeProcesses` | {'int': 809} |
| `chromeProfiles` | {'int': 809} |
| `chromeRendererMaxPssKb` | {'int': 809} |
| `chromeRendererPssKb` | {'int': 809} |
| `chromeRenderers` | {'int': 809} |
| `chromeTabs` | {'int': 809} |
| `chromeTabsProbedProfiles` | {'int': 809} |
| `chromeUtilityPssKb` | {'int': 809} |
| `desktopPssKb` | {'int': 809} |
| `hostPssKb` | {'int': 809} |
| `initMode` | {'str': 809} |
| `kind` | {'str': 809} |
| `memAvailableKb` | {'int': 809} |
| `memTotalKb` | {'int': 809} |
| `memoryTuning` | {'bool': 809} |
| `otherPssKb` | {'int': 809} |
| `processes` | {'int': 809} |
| `pssFallbackProcesses` | {'int': 809} |
| `pssShmemKb` | {'int': 809} |
| `shmemKb` | {'int': 809} |
| `systemdProcesses` | {'int': 809} |
| `systemdPssKb` | {'int': 809} |
| `tmpfsDevShmKb` | {'int': 809} |
| `tmpfsOtherKb` | {'int': 809} |
| `tmpfsRunKb` | {'int': 809} |
| `tmpfsRunUserKb` | {'int': 809} |
| `tmpfsTailnetKb` | {'int': 809} |
| `tmpfsTotalUsedKb` | {'int': 809} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 809} |
| `boundedLogPssKb` | {'int': 809} |
| `boxNodeOtherPssKb` | {'int': 809} |
| `boxSystemPssKb` | {'int': 809} |
| `cookiePersistPssKb` | {'int': 809} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 809} |
| `desktopOtherPssKb` | {'int': 809} |
| `egressTunnelPssKb` | {'int': 809} |
| `execDaemonPrimaryPssKb` | {'int': 809} |
| `execDaemonWindowProcesses` | {'int': 809} |
| `execDaemonWindowPssKb` | {'int': 809} |
| `exitWatchPssKb` | {'int': 809} |
| `kind` | {'str': 809} |
| `memoryTuning` | {'bool': 809} |
| `memoryWatchPssKb` | {'int': 809} |
| `picomPssKb` | {'int': 809} |
| `playwrightServerPssKb` | {'int': 809} |
| `playwrightWorkerPssKb` | {'int': 809} |
| `sandHostPssKb` | {'int': 809} |
| `sessionSyncPssKb` | {'int': 809} |
| `storeFusePssKb` | {'int': 809} |
| `supervisorPssKb` | {'int': 809} |
| `systemdJournaldPssKb` | {'int': 809} |
| `systemdOtherPssKb` | {'int': 809} |
| `trustAnchorsPssKb` | {'int': 809} |
| `uaGovernorPssKb` | {'int': 809} |
| `unrecognizedNodeProcesses` | {'int': 809} |
| `unrecognizedNodePssKb` | {'int': 809} |
| `unrecognizedOtherPssKb` | {'int': 809} |
| `webBotAuthPssKb` | {'int': 809} |
| `websockifyPssKb` | {'int': 809} |
| `windowRouterPssKb` | {'int': 809} |
| `x11vncPssKb` | {'int': 809} |
| `xfcePanelPssKb` | {'int': 809} |
| `xfwm4PssKb` | {'int': 809} |
| `xvfbPssKb` | {'int': 809} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 162} |
| `kind` | {'str': 162} |
| `source` | {'str': 162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=809 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
