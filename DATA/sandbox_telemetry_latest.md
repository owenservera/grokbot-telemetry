# sandbox_telemetry_parse — 2026-12-29 19:07:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1927587 lines=2743
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1244 |
| `process_role_sample` | 1244 |
| `store_fuse_start` | 247 |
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
| `chromeBrowserPssKb` | {'int': 1244} |
| `chromeGpuPssKb` | {'int': 1244} |
| `chromeOtherPssKb` | {'int': 1244} |
| `chromeProcesses` | {'int': 1244} |
| `chromeProfiles` | {'int': 1244} |
| `chromeRendererMaxPssKb` | {'int': 1244} |
| `chromeRendererPssKb` | {'int': 1244} |
| `chromeRenderers` | {'int': 1244} |
| `chromeTabs` | {'int': 1244} |
| `chromeTabsProbedProfiles` | {'int': 1244} |
| `chromeUtilityPssKb` | {'int': 1244} |
| `desktopPssKb` | {'int': 1244} |
| `hostPssKb` | {'int': 1244} |
| `initMode` | {'str': 1244} |
| `kind` | {'str': 1244} |
| `memAvailableKb` | {'int': 1244} |
| `memTotalKb` | {'int': 1244} |
| `memoryTuning` | {'bool': 1244} |
| `otherPssKb` | {'int': 1244} |
| `processes` | {'int': 1244} |
| `pssFallbackProcesses` | {'int': 1244} |
| `pssShmemKb` | {'int': 1244} |
| `shmemKb` | {'int': 1244} |
| `systemdProcesses` | {'int': 1244} |
| `systemdPssKb` | {'int': 1244} |
| `tmpfsDevShmKb` | {'int': 1244} |
| `tmpfsOtherKb` | {'int': 1244} |
| `tmpfsRunKb` | {'int': 1244} |
| `tmpfsRunUserKb` | {'int': 1244} |
| `tmpfsTailnetKb` | {'int': 1244} |
| `tmpfsTotalUsedKb` | {'int': 1244} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1244} |
| `boundedLogPssKb` | {'int': 1244} |
| `boxNodeOtherPssKb` | {'int': 1244} |
| `boxSystemPssKb` | {'int': 1244} |
| `cookiePersistPssKb` | {'int': 1244} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1244} |
| `desktopOtherPssKb` | {'int': 1244} |
| `egressTunnelPssKb` | {'int': 1244} |
| `execDaemonPrimaryPssKb` | {'int': 1244} |
| `execDaemonWindowProcesses` | {'int': 1244} |
| `execDaemonWindowPssKb` | {'int': 1244} |
| `exitWatchPssKb` | {'int': 1244} |
| `kind` | {'str': 1244} |
| `memoryTuning` | {'bool': 1244} |
| `memoryWatchPssKb` | {'int': 1244} |
| `picomPssKb` | {'int': 1244} |
| `playwrightServerPssKb` | {'int': 1244} |
| `playwrightWorkerPssKb` | {'int': 1244} |
| `sandHostPssKb` | {'int': 1244} |
| `sessionSyncPssKb` | {'int': 1244} |
| `storeFusePssKb` | {'int': 1244} |
| `supervisorPssKb` | {'int': 1244} |
| `systemdJournaldPssKb` | {'int': 1244} |
| `systemdOtherPssKb` | {'int': 1244} |
| `trustAnchorsPssKb` | {'int': 1244} |
| `uaGovernorPssKb` | {'int': 1244} |
| `unrecognizedNodeProcesses` | {'int': 1244} |
| `unrecognizedNodePssKb` | {'int': 1244} |
| `unrecognizedOtherPssKb` | {'int': 1244} |
| `webBotAuthPssKb` | {'int': 1244} |
| `websockifyPssKb` | {'int': 1244} |
| `windowRouterPssKb` | {'int': 1244} |
| `x11vncPssKb` | {'int': 1244} |
| `xfcePanelPssKb` | {'int': 1244} |
| `xfwm4PssKb` | {'int': 1244} |
| `xvfbPssKb` | {'int': 1244} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 247} |
| `kind` | {'str': 247} |
| `source` | {'str': 247} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1244 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
