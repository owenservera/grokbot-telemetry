# sandbox_telemetry_parse — 2026-12-30 10:41:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2978787 lines=4227
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1923 |
| `process_role_sample` | 1923 |
| `store_fuse_start` | 373 |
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
| `chromeBrowserPssKb` | {'int': 1923} |
| `chromeGpuPssKb` | {'int': 1923} |
| `chromeOtherPssKb` | {'int': 1923} |
| `chromeProcesses` | {'int': 1923} |
| `chromeProfiles` | {'int': 1923} |
| `chromeRendererMaxPssKb` | {'int': 1923} |
| `chromeRendererPssKb` | {'int': 1923} |
| `chromeRenderers` | {'int': 1923} |
| `chromeTabs` | {'int': 1923} |
| `chromeTabsProbedProfiles` | {'int': 1923} |
| `chromeUtilityPssKb` | {'int': 1923} |
| `desktopPssKb` | {'int': 1923} |
| `hostPssKb` | {'int': 1923} |
| `initMode` | {'str': 1923} |
| `kind` | {'str': 1923} |
| `memAvailableKb` | {'int': 1923} |
| `memTotalKb` | {'int': 1923} |
| `memoryTuning` | {'bool': 1923} |
| `otherPssKb` | {'int': 1923} |
| `processes` | {'int': 1923} |
| `pssFallbackProcesses` | {'int': 1923} |
| `pssShmemKb` | {'int': 1923} |
| `shmemKb` | {'int': 1923} |
| `systemdProcesses` | {'int': 1923} |
| `systemdPssKb` | {'int': 1923} |
| `tmpfsDevShmKb` | {'int': 1923} |
| `tmpfsOtherKb` | {'int': 1923} |
| `tmpfsRunKb` | {'int': 1923} |
| `tmpfsRunUserKb` | {'int': 1923} |
| `tmpfsTailnetKb` | {'int': 1923} |
| `tmpfsTotalUsedKb` | {'int': 1923} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1923} |
| `boundedLogPssKb` | {'int': 1923} |
| `boxNodeOtherPssKb` | {'int': 1923} |
| `boxSystemPssKb` | {'int': 1923} |
| `cookiePersistPssKb` | {'int': 1923} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1923} |
| `desktopOtherPssKb` | {'int': 1923} |
| `egressTunnelPssKb` | {'int': 1923} |
| `execDaemonPrimaryPssKb` | {'int': 1923} |
| `execDaemonWindowProcesses` | {'int': 1923} |
| `execDaemonWindowPssKb` | {'int': 1923} |
| `exitWatchPssKb` | {'int': 1923} |
| `kind` | {'str': 1923} |
| `memoryTuning` | {'bool': 1923} |
| `memoryWatchPssKb` | {'int': 1923} |
| `picomPssKb` | {'int': 1923} |
| `playwrightServerPssKb` | {'int': 1923} |
| `playwrightWorkerPssKb` | {'int': 1923} |
| `sandHostPssKb` | {'int': 1923} |
| `sessionSyncPssKb` | {'int': 1923} |
| `storeFusePssKb` | {'int': 1923} |
| `supervisorPssKb` | {'int': 1923} |
| `systemdJournaldPssKb` | {'int': 1923} |
| `systemdOtherPssKb` | {'int': 1923} |
| `trustAnchorsPssKb` | {'int': 1923} |
| `uaGovernorPssKb` | {'int': 1923} |
| `unrecognizedNodeProcesses` | {'int': 1923} |
| `unrecognizedNodePssKb` | {'int': 1923} |
| `unrecognizedOtherPssKb` | {'int': 1923} |
| `webBotAuthPssKb` | {'int': 1923} |
| `websockifyPssKb` | {'int': 1923} |
| `windowRouterPssKb` | {'int': 1923} |
| `x11vncPssKb` | {'int': 1923} |
| `xfcePanelPssKb` | {'int': 1923} |
| `xfwm4PssKb` | {'int': 1923} |
| `xvfbPssKb` | {'int': 1923} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 373} |
| `kind` | {'str': 373} |
| `source` | {'str': 373} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1923 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
