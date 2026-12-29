# sandbox_telemetry_parse — 2026-12-29 11:10:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1408971 lines=2008
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 909 |
| `process_role_sample` | 909 |
| `store_fuse_start` | 182 |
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
| `chromeBrowserPssKb` | {'int': 909} |
| `chromeGpuPssKb` | {'int': 909} |
| `chromeOtherPssKb` | {'int': 909} |
| `chromeProcesses` | {'int': 909} |
| `chromeProfiles` | {'int': 909} |
| `chromeRendererMaxPssKb` | {'int': 909} |
| `chromeRendererPssKb` | {'int': 909} |
| `chromeRenderers` | {'int': 909} |
| `chromeTabs` | {'int': 909} |
| `chromeTabsProbedProfiles` | {'int': 909} |
| `chromeUtilityPssKb` | {'int': 909} |
| `desktopPssKb` | {'int': 909} |
| `hostPssKb` | {'int': 909} |
| `initMode` | {'str': 909} |
| `kind` | {'str': 909} |
| `memAvailableKb` | {'int': 909} |
| `memTotalKb` | {'int': 909} |
| `memoryTuning` | {'bool': 909} |
| `otherPssKb` | {'int': 909} |
| `processes` | {'int': 909} |
| `pssFallbackProcesses` | {'int': 909} |
| `pssShmemKb` | {'int': 909} |
| `shmemKb` | {'int': 909} |
| `systemdProcesses` | {'int': 909} |
| `systemdPssKb` | {'int': 909} |
| `tmpfsDevShmKb` | {'int': 909} |
| `tmpfsOtherKb` | {'int': 909} |
| `tmpfsRunKb` | {'int': 909} |
| `tmpfsRunUserKb` | {'int': 909} |
| `tmpfsTailnetKb` | {'int': 909} |
| `tmpfsTotalUsedKb` | {'int': 909} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 909} |
| `boundedLogPssKb` | {'int': 909} |
| `boxNodeOtherPssKb` | {'int': 909} |
| `boxSystemPssKb` | {'int': 909} |
| `cookiePersistPssKb` | {'int': 909} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 909} |
| `desktopOtherPssKb` | {'int': 909} |
| `egressTunnelPssKb` | {'int': 909} |
| `execDaemonPrimaryPssKb` | {'int': 909} |
| `execDaemonWindowProcesses` | {'int': 909} |
| `execDaemonWindowPssKb` | {'int': 909} |
| `exitWatchPssKb` | {'int': 909} |
| `kind` | {'str': 909} |
| `memoryTuning` | {'bool': 909} |
| `memoryWatchPssKb` | {'int': 909} |
| `picomPssKb` | {'int': 909} |
| `playwrightServerPssKb` | {'int': 909} |
| `playwrightWorkerPssKb` | {'int': 909} |
| `sandHostPssKb` | {'int': 909} |
| `sessionSyncPssKb` | {'int': 909} |
| `storeFusePssKb` | {'int': 909} |
| `supervisorPssKb` | {'int': 909} |
| `systemdJournaldPssKb` | {'int': 909} |
| `systemdOtherPssKb` | {'int': 909} |
| `trustAnchorsPssKb` | {'int': 909} |
| `uaGovernorPssKb` | {'int': 909} |
| `unrecognizedNodeProcesses` | {'int': 909} |
| `unrecognizedNodePssKb` | {'int': 909} |
| `unrecognizedOtherPssKb` | {'int': 909} |
| `webBotAuthPssKb` | {'int': 909} |
| `websockifyPssKb` | {'int': 909} |
| `windowRouterPssKb` | {'int': 909} |
| `x11vncPssKb` | {'int': 909} |
| `xfcePanelPssKb` | {'int': 909} |
| `xfwm4PssKb` | {'int': 909} |
| `xvfbPssKb` | {'int': 909} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 182} |
| `kind` | {'str': 182} |
| `source` | {'str': 182} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=909 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
