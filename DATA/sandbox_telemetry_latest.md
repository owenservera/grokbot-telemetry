# sandbox_telemetry_parse — 2026-12-31 18:39:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5038849 lines=7184
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3251 |
| `process_role_sample` | 3251 |
| `store_fuse_start` | 670 |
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
| `chromeBrowserPssKb` | {'int': 3251} |
| `chromeGpuPssKb` | {'int': 3251} |
| `chromeOtherPssKb` | {'int': 3251} |
| `chromeProcesses` | {'int': 3251} |
| `chromeProfiles` | {'int': 3251} |
| `chromeRendererMaxPssKb` | {'int': 3251} |
| `chromeRendererPssKb` | {'int': 3251} |
| `chromeRenderers` | {'int': 3251} |
| `chromeTabs` | {'int': 3251} |
| `chromeTabsProbedProfiles` | {'int': 3251} |
| `chromeUtilityPssKb` | {'int': 3251} |
| `desktopPssKb` | {'int': 3251} |
| `hostPssKb` | {'int': 3251} |
| `initMode` | {'str': 3251} |
| `kind` | {'str': 3251} |
| `memAvailableKb` | {'int': 3251} |
| `memTotalKb` | {'int': 3251} |
| `memoryTuning` | {'bool': 3251} |
| `otherPssKb` | {'int': 3251} |
| `processes` | {'int': 3251} |
| `pssFallbackProcesses` | {'int': 3251} |
| `pssShmemKb` | {'int': 3251} |
| `shmemKb` | {'int': 3251} |
| `systemdProcesses` | {'int': 3251} |
| `systemdPssKb` | {'int': 3251} |
| `tmpfsDevShmKb` | {'int': 3251} |
| `tmpfsOtherKb` | {'int': 3251} |
| `tmpfsRunKb` | {'int': 3251} |
| `tmpfsRunUserKb` | {'int': 3251} |
| `tmpfsTailnetKb` | {'int': 3251} |
| `tmpfsTotalUsedKb` | {'int': 3251} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3251} |
| `boundedLogPssKb` | {'int': 3251} |
| `boxNodeOtherPssKb` | {'int': 3251} |
| `boxSystemPssKb` | {'int': 3251} |
| `cookiePersistPssKb` | {'int': 3251} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3251} |
| `desktopOtherPssKb` | {'int': 3251} |
| `egressTunnelPssKb` | {'int': 3251} |
| `execDaemonPrimaryPssKb` | {'int': 3251} |
| `execDaemonWindowProcesses` | {'int': 3251} |
| `execDaemonWindowPssKb` | {'int': 3251} |
| `exitWatchPssKb` | {'int': 3251} |
| `kind` | {'str': 3251} |
| `memoryTuning` | {'bool': 3251} |
| `memoryWatchPssKb` | {'int': 3251} |
| `picomPssKb` | {'int': 3251} |
| `playwrightServerPssKb` | {'int': 3251} |
| `playwrightWorkerPssKb` | {'int': 3251} |
| `sandHostPssKb` | {'int': 3251} |
| `sessionSyncPssKb` | {'int': 3251} |
| `storeFusePssKb` | {'int': 3251} |
| `supervisorPssKb` | {'int': 3251} |
| `systemdJournaldPssKb` | {'int': 3251} |
| `systemdOtherPssKb` | {'int': 3251} |
| `trustAnchorsPssKb` | {'int': 3251} |
| `uaGovernorPssKb` | {'int': 3251} |
| `unrecognizedNodeProcesses` | {'int': 3251} |
| `unrecognizedNodePssKb` | {'int': 3251} |
| `unrecognizedOtherPssKb` | {'int': 3251} |
| `webBotAuthPssKb` | {'int': 3251} |
| `websockifyPssKb` | {'int': 3251} |
| `windowRouterPssKb` | {'int': 3251} |
| `x11vncPssKb` | {'int': 3251} |
| `xfcePanelPssKb` | {'int': 3251} |
| `xfwm4PssKb` | {'int': 3251} |
| `xvfbPssKb` | {'int': 3251} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 670} |
| `kind` | {'str': 670} |
| `source` | {'str': 670} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3251 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
