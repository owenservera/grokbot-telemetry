# sandbox_telemetry_parse — 2026-12-29 10:20:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1350023 lines=1923
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 871 |
| `process_role_sample` | 871 |
| `store_fuse_start` | 173 |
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
| `chromeBrowserPssKb` | {'int': 871} |
| `chromeGpuPssKb` | {'int': 871} |
| `chromeOtherPssKb` | {'int': 871} |
| `chromeProcesses` | {'int': 871} |
| `chromeProfiles` | {'int': 871} |
| `chromeRendererMaxPssKb` | {'int': 871} |
| `chromeRendererPssKb` | {'int': 871} |
| `chromeRenderers` | {'int': 871} |
| `chromeTabs` | {'int': 871} |
| `chromeTabsProbedProfiles` | {'int': 871} |
| `chromeUtilityPssKb` | {'int': 871} |
| `desktopPssKb` | {'int': 871} |
| `hostPssKb` | {'int': 871} |
| `initMode` | {'str': 871} |
| `kind` | {'str': 871} |
| `memAvailableKb` | {'int': 871} |
| `memTotalKb` | {'int': 871} |
| `memoryTuning` | {'bool': 871} |
| `otherPssKb` | {'int': 871} |
| `processes` | {'int': 871} |
| `pssFallbackProcesses` | {'int': 871} |
| `pssShmemKb` | {'int': 871} |
| `shmemKb` | {'int': 871} |
| `systemdProcesses` | {'int': 871} |
| `systemdPssKb` | {'int': 871} |
| `tmpfsDevShmKb` | {'int': 871} |
| `tmpfsOtherKb` | {'int': 871} |
| `tmpfsRunKb` | {'int': 871} |
| `tmpfsRunUserKb` | {'int': 871} |
| `tmpfsTailnetKb` | {'int': 871} |
| `tmpfsTotalUsedKb` | {'int': 871} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 871} |
| `boundedLogPssKb` | {'int': 871} |
| `boxNodeOtherPssKb` | {'int': 871} |
| `boxSystemPssKb` | {'int': 871} |
| `cookiePersistPssKb` | {'int': 871} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 871} |
| `desktopOtherPssKb` | {'int': 871} |
| `egressTunnelPssKb` | {'int': 871} |
| `execDaemonPrimaryPssKb` | {'int': 871} |
| `execDaemonWindowProcesses` | {'int': 871} |
| `execDaemonWindowPssKb` | {'int': 871} |
| `exitWatchPssKb` | {'int': 871} |
| `kind` | {'str': 871} |
| `memoryTuning` | {'bool': 871} |
| `memoryWatchPssKb` | {'int': 871} |
| `picomPssKb` | {'int': 871} |
| `playwrightServerPssKb` | {'int': 871} |
| `playwrightWorkerPssKb` | {'int': 871} |
| `sandHostPssKb` | {'int': 871} |
| `sessionSyncPssKb` | {'int': 871} |
| `storeFusePssKb` | {'int': 871} |
| `supervisorPssKb` | {'int': 871} |
| `systemdJournaldPssKb` | {'int': 871} |
| `systemdOtherPssKb` | {'int': 871} |
| `trustAnchorsPssKb` | {'int': 871} |
| `uaGovernorPssKb` | {'int': 871} |
| `unrecognizedNodeProcesses` | {'int': 871} |
| `unrecognizedNodePssKb` | {'int': 871} |
| `unrecognizedOtherPssKb` | {'int': 871} |
| `webBotAuthPssKb` | {'int': 871} |
| `websockifyPssKb` | {'int': 871} |
| `windowRouterPssKb` | {'int': 871} |
| `x11vncPssKb` | {'int': 871} |
| `xfcePanelPssKb` | {'int': 871} |
| `xfwm4PssKb` | {'int': 871} |
| `xvfbPssKb` | {'int': 871} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 173} |
| `kind` | {'str': 173} |
| `source` | {'str': 173} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=871 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
