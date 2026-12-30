# sandbox_telemetry_parse — 2026-12-30 12:52:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3124340 lines=4432
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2017 |
| `process_role_sample` | 2017 |
| `store_fuse_start` | 390 |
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
| `chromeBrowserPssKb` | {'int': 2017} |
| `chromeGpuPssKb` | {'int': 2017} |
| `chromeOtherPssKb` | {'int': 2017} |
| `chromeProcesses` | {'int': 2017} |
| `chromeProfiles` | {'int': 2017} |
| `chromeRendererMaxPssKb` | {'int': 2017} |
| `chromeRendererPssKb` | {'int': 2017} |
| `chromeRenderers` | {'int': 2017} |
| `chromeTabs` | {'int': 2017} |
| `chromeTabsProbedProfiles` | {'int': 2017} |
| `chromeUtilityPssKb` | {'int': 2017} |
| `desktopPssKb` | {'int': 2017} |
| `hostPssKb` | {'int': 2017} |
| `initMode` | {'str': 2017} |
| `kind` | {'str': 2017} |
| `memAvailableKb` | {'int': 2017} |
| `memTotalKb` | {'int': 2017} |
| `memoryTuning` | {'bool': 2017} |
| `otherPssKb` | {'int': 2017} |
| `processes` | {'int': 2017} |
| `pssFallbackProcesses` | {'int': 2017} |
| `pssShmemKb` | {'int': 2017} |
| `shmemKb` | {'int': 2017} |
| `systemdProcesses` | {'int': 2017} |
| `systemdPssKb` | {'int': 2017} |
| `tmpfsDevShmKb` | {'int': 2017} |
| `tmpfsOtherKb` | {'int': 2017} |
| `tmpfsRunKb` | {'int': 2017} |
| `tmpfsRunUserKb` | {'int': 2017} |
| `tmpfsTailnetKb` | {'int': 2017} |
| `tmpfsTotalUsedKb` | {'int': 2017} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2017} |
| `boundedLogPssKb` | {'int': 2017} |
| `boxNodeOtherPssKb` | {'int': 2017} |
| `boxSystemPssKb` | {'int': 2017} |
| `cookiePersistPssKb` | {'int': 2017} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2017} |
| `desktopOtherPssKb` | {'int': 2017} |
| `egressTunnelPssKb` | {'int': 2017} |
| `execDaemonPrimaryPssKb` | {'int': 2017} |
| `execDaemonWindowProcesses` | {'int': 2017} |
| `execDaemonWindowPssKb` | {'int': 2017} |
| `exitWatchPssKb` | {'int': 2017} |
| `kind` | {'str': 2017} |
| `memoryTuning` | {'bool': 2017} |
| `memoryWatchPssKb` | {'int': 2017} |
| `picomPssKb` | {'int': 2017} |
| `playwrightServerPssKb` | {'int': 2017} |
| `playwrightWorkerPssKb` | {'int': 2017} |
| `sandHostPssKb` | {'int': 2017} |
| `sessionSyncPssKb` | {'int': 2017} |
| `storeFusePssKb` | {'int': 2017} |
| `supervisorPssKb` | {'int': 2017} |
| `systemdJournaldPssKb` | {'int': 2017} |
| `systemdOtherPssKb` | {'int': 2017} |
| `trustAnchorsPssKb` | {'int': 2017} |
| `uaGovernorPssKb` | {'int': 2017} |
| `unrecognizedNodeProcesses` | {'int': 2017} |
| `unrecognizedNodePssKb` | {'int': 2017} |
| `unrecognizedOtherPssKb` | {'int': 2017} |
| `webBotAuthPssKb` | {'int': 2017} |
| `websockifyPssKb` | {'int': 2017} |
| `windowRouterPssKb` | {'int': 2017} |
| `x11vncPssKb` | {'int': 2017} |
| `xfcePanelPssKb` | {'int': 2017} |
| `xfwm4PssKb` | {'int': 2017} |
| `xvfbPssKb` | {'int': 2017} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 390} |
| `kind` | {'str': 390} |
| `source` | {'str': 390} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2017 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
