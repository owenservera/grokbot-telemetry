# sandbox_telemetry_parse — 2026-12-28 17:25:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=212741 lines=307
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 137 |
| `process_role_sample` | 137 |
| `store_fuse_start` | 25 |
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
| `chromeBrowserPssKb` | {'int': 137} |
| `chromeGpuPssKb` | {'int': 137} |
| `chromeOtherPssKb` | {'int': 137} |
| `chromeProcesses` | {'int': 137} |
| `chromeProfiles` | {'int': 137} |
| `chromeRendererMaxPssKb` | {'int': 137} |
| `chromeRendererPssKb` | {'int': 137} |
| `chromeRenderers` | {'int': 137} |
| `chromeTabs` | {'int': 137} |
| `chromeTabsProbedProfiles` | {'int': 137} |
| `chromeUtilityPssKb` | {'int': 137} |
| `desktopPssKb` | {'int': 137} |
| `hostPssKb` | {'int': 137} |
| `initMode` | {'str': 137} |
| `kind` | {'str': 137} |
| `memAvailableKb` | {'int': 137} |
| `memTotalKb` | {'int': 137} |
| `memoryTuning` | {'bool': 137} |
| `otherPssKb` | {'int': 137} |
| `processes` | {'int': 137} |
| `pssFallbackProcesses` | {'int': 137} |
| `pssShmemKb` | {'int': 137} |
| `shmemKb` | {'int': 137} |
| `systemdProcesses` | {'int': 137} |
| `systemdPssKb` | {'int': 137} |
| `tmpfsDevShmKb` | {'int': 137} |
| `tmpfsOtherKb` | {'int': 137} |
| `tmpfsRunKb` | {'int': 137} |
| `tmpfsRunUserKb` | {'int': 137} |
| `tmpfsTailnetKb` | {'int': 137} |
| `tmpfsTotalUsedKb` | {'int': 137} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 137} |
| `boundedLogPssKb` | {'int': 137} |
| `boxNodeOtherPssKb` | {'int': 137} |
| `boxSystemPssKb` | {'int': 137} |
| `cookiePersistPssKb` | {'int': 137} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 137} |
| `desktopOtherPssKb` | {'int': 137} |
| `egressTunnelPssKb` | {'int': 137} |
| `execDaemonPrimaryPssKb` | {'int': 137} |
| `execDaemonWindowProcesses` | {'int': 137} |
| `execDaemonWindowPssKb` | {'int': 137} |
| `exitWatchPssKb` | {'int': 137} |
| `kind` | {'str': 137} |
| `memoryTuning` | {'bool': 137} |
| `memoryWatchPssKb` | {'int': 137} |
| `picomPssKb` | {'int': 137} |
| `playwrightServerPssKb` | {'int': 137} |
| `playwrightWorkerPssKb` | {'int': 137} |
| `sandHostPssKb` | {'int': 137} |
| `sessionSyncPssKb` | {'int': 137} |
| `storeFusePssKb` | {'int': 137} |
| `supervisorPssKb` | {'int': 137} |
| `systemdJournaldPssKb` | {'int': 137} |
| `systemdOtherPssKb` | {'int': 137} |
| `trustAnchorsPssKb` | {'int': 137} |
| `uaGovernorPssKb` | {'int': 137} |
| `unrecognizedNodeProcesses` | {'int': 137} |
| `unrecognizedNodePssKb` | {'int': 137} |
| `unrecognizedOtherPssKb` | {'int': 137} |
| `webBotAuthPssKb` | {'int': 137} |
| `websockifyPssKb` | {'int': 137} |
| `windowRouterPssKb` | {'int': 137} |
| `x11vncPssKb` | {'int': 137} |
| `xfcePanelPssKb` | {'int': 137} |
| `xfwm4PssKb` | {'int': 137} |
| `xvfbPssKb` | {'int': 137} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 25} |
| `kind` | {'str': 25} |
| `source` | {'str': 25} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=137 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
