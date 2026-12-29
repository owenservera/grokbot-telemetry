# sandbox_telemetry_parse — 2026-12-29 10:30:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1364056 lines=1944
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 880 |
| `process_role_sample` | 880 |
| `store_fuse_start` | 176 |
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
| `chromeBrowserPssKb` | {'int': 880} |
| `chromeGpuPssKb` | {'int': 880} |
| `chromeOtherPssKb` | {'int': 880} |
| `chromeProcesses` | {'int': 880} |
| `chromeProfiles` | {'int': 880} |
| `chromeRendererMaxPssKb` | {'int': 880} |
| `chromeRendererPssKb` | {'int': 880} |
| `chromeRenderers` | {'int': 880} |
| `chromeTabs` | {'int': 880} |
| `chromeTabsProbedProfiles` | {'int': 880} |
| `chromeUtilityPssKb` | {'int': 880} |
| `desktopPssKb` | {'int': 880} |
| `hostPssKb` | {'int': 880} |
| `initMode` | {'str': 880} |
| `kind` | {'str': 880} |
| `memAvailableKb` | {'int': 880} |
| `memTotalKb` | {'int': 880} |
| `memoryTuning` | {'bool': 880} |
| `otherPssKb` | {'int': 880} |
| `processes` | {'int': 880} |
| `pssFallbackProcesses` | {'int': 880} |
| `pssShmemKb` | {'int': 880} |
| `shmemKb` | {'int': 880} |
| `systemdProcesses` | {'int': 880} |
| `systemdPssKb` | {'int': 880} |
| `tmpfsDevShmKb` | {'int': 880} |
| `tmpfsOtherKb` | {'int': 880} |
| `tmpfsRunKb` | {'int': 880} |
| `tmpfsRunUserKb` | {'int': 880} |
| `tmpfsTailnetKb` | {'int': 880} |
| `tmpfsTotalUsedKb` | {'int': 880} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 880} |
| `boundedLogPssKb` | {'int': 880} |
| `boxNodeOtherPssKb` | {'int': 880} |
| `boxSystemPssKb` | {'int': 880} |
| `cookiePersistPssKb` | {'int': 880} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 880} |
| `desktopOtherPssKb` | {'int': 880} |
| `egressTunnelPssKb` | {'int': 880} |
| `execDaemonPrimaryPssKb` | {'int': 880} |
| `execDaemonWindowProcesses` | {'int': 880} |
| `execDaemonWindowPssKb` | {'int': 880} |
| `exitWatchPssKb` | {'int': 880} |
| `kind` | {'str': 880} |
| `memoryTuning` | {'bool': 880} |
| `memoryWatchPssKb` | {'int': 880} |
| `picomPssKb` | {'int': 880} |
| `playwrightServerPssKb` | {'int': 880} |
| `playwrightWorkerPssKb` | {'int': 880} |
| `sandHostPssKb` | {'int': 880} |
| `sessionSyncPssKb` | {'int': 880} |
| `storeFusePssKb` | {'int': 880} |
| `supervisorPssKb` | {'int': 880} |
| `systemdJournaldPssKb` | {'int': 880} |
| `systemdOtherPssKb` | {'int': 880} |
| `trustAnchorsPssKb` | {'int': 880} |
| `uaGovernorPssKb` | {'int': 880} |
| `unrecognizedNodeProcesses` | {'int': 880} |
| `unrecognizedNodePssKb` | {'int': 880} |
| `unrecognizedOtherPssKb` | {'int': 880} |
| `webBotAuthPssKb` | {'int': 880} |
| `websockifyPssKb` | {'int': 880} |
| `windowRouterPssKb` | {'int': 880} |
| `x11vncPssKb` | {'int': 880} |
| `xfcePanelPssKb` | {'int': 880} |
| `xfwm4PssKb` | {'int': 880} |
| `xvfbPssKb` | {'int': 880} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 176} |
| `kind` | {'str': 176} |
| `source` | {'str': 176} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=880 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
