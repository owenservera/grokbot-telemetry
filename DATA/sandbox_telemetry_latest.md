# sandbox_telemetry_parse — 2026-12-28 18:15:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=265503 lines=384
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 171 |
| `process_role_sample` | 171 |
| `store_fuse_start` | 34 |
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
| `chromeBrowserPssKb` | {'int': 171} |
| `chromeGpuPssKb` | {'int': 171} |
| `chromeOtherPssKb` | {'int': 171} |
| `chromeProcesses` | {'int': 171} |
| `chromeProfiles` | {'int': 171} |
| `chromeRendererMaxPssKb` | {'int': 171} |
| `chromeRendererPssKb` | {'int': 171} |
| `chromeRenderers` | {'int': 171} |
| `chromeTabs` | {'int': 171} |
| `chromeTabsProbedProfiles` | {'int': 171} |
| `chromeUtilityPssKb` | {'int': 171} |
| `desktopPssKb` | {'int': 171} |
| `hostPssKb` | {'int': 171} |
| `initMode` | {'str': 171} |
| `kind` | {'str': 171} |
| `memAvailableKb` | {'int': 171} |
| `memTotalKb` | {'int': 171} |
| `memoryTuning` | {'bool': 171} |
| `otherPssKb` | {'int': 171} |
| `processes` | {'int': 171} |
| `pssFallbackProcesses` | {'int': 171} |
| `pssShmemKb` | {'int': 171} |
| `shmemKb` | {'int': 171} |
| `systemdProcesses` | {'int': 171} |
| `systemdPssKb` | {'int': 171} |
| `tmpfsDevShmKb` | {'int': 171} |
| `tmpfsOtherKb` | {'int': 171} |
| `tmpfsRunKb` | {'int': 171} |
| `tmpfsRunUserKb` | {'int': 171} |
| `tmpfsTailnetKb` | {'int': 171} |
| `tmpfsTotalUsedKb` | {'int': 171} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 171} |
| `boundedLogPssKb` | {'int': 171} |
| `boxNodeOtherPssKb` | {'int': 171} |
| `boxSystemPssKb` | {'int': 171} |
| `cookiePersistPssKb` | {'int': 171} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 171} |
| `desktopOtherPssKb` | {'int': 171} |
| `egressTunnelPssKb` | {'int': 171} |
| `execDaemonPrimaryPssKb` | {'int': 171} |
| `execDaemonWindowProcesses` | {'int': 171} |
| `execDaemonWindowPssKb` | {'int': 171} |
| `exitWatchPssKb` | {'int': 171} |
| `kind` | {'str': 171} |
| `memoryTuning` | {'bool': 171} |
| `memoryWatchPssKb` | {'int': 171} |
| `picomPssKb` | {'int': 171} |
| `playwrightServerPssKb` | {'int': 171} |
| `playwrightWorkerPssKb` | {'int': 171} |
| `sandHostPssKb` | {'int': 171} |
| `sessionSyncPssKb` | {'int': 171} |
| `storeFusePssKb` | {'int': 171} |
| `supervisorPssKb` | {'int': 171} |
| `systemdJournaldPssKb` | {'int': 171} |
| `systemdOtherPssKb` | {'int': 171} |
| `trustAnchorsPssKb` | {'int': 171} |
| `uaGovernorPssKb` | {'int': 171} |
| `unrecognizedNodeProcesses` | {'int': 171} |
| `unrecognizedNodePssKb` | {'int': 171} |
| `unrecognizedOtherPssKb` | {'int': 171} |
| `webBotAuthPssKb` | {'int': 171} |
| `websockifyPssKb` | {'int': 171} |
| `windowRouterPssKb` | {'int': 171} |
| `x11vncPssKb` | {'int': 171} |
| `xfcePanelPssKb` | {'int': 171} |
| `xfwm4PssKb` | {'int': 171} |
| `xvfbPssKb` | {'int': 171} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 34} |
| `kind` | {'str': 34} |
| `source` | {'str': 34} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=171 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
