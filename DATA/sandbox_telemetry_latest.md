# sandbox_telemetry_parse — 2026-12-29 09:00:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1255626 lines=1790
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 810 |
| `process_role_sample` | 810 |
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
| `chromeBrowserPssKb` | {'int': 810} |
| `chromeGpuPssKb` | {'int': 810} |
| `chromeOtherPssKb` | {'int': 810} |
| `chromeProcesses` | {'int': 810} |
| `chromeProfiles` | {'int': 810} |
| `chromeRendererMaxPssKb` | {'int': 810} |
| `chromeRendererPssKb` | {'int': 810} |
| `chromeRenderers` | {'int': 810} |
| `chromeTabs` | {'int': 810} |
| `chromeTabsProbedProfiles` | {'int': 810} |
| `chromeUtilityPssKb` | {'int': 810} |
| `desktopPssKb` | {'int': 810} |
| `hostPssKb` | {'int': 810} |
| `initMode` | {'str': 810} |
| `kind` | {'str': 810} |
| `memAvailableKb` | {'int': 810} |
| `memTotalKb` | {'int': 810} |
| `memoryTuning` | {'bool': 810} |
| `otherPssKb` | {'int': 810} |
| `processes` | {'int': 810} |
| `pssFallbackProcesses` | {'int': 810} |
| `pssShmemKb` | {'int': 810} |
| `shmemKb` | {'int': 810} |
| `systemdProcesses` | {'int': 810} |
| `systemdPssKb` | {'int': 810} |
| `tmpfsDevShmKb` | {'int': 810} |
| `tmpfsOtherKb` | {'int': 810} |
| `tmpfsRunKb` | {'int': 810} |
| `tmpfsRunUserKb` | {'int': 810} |
| `tmpfsTailnetKb` | {'int': 810} |
| `tmpfsTotalUsedKb` | {'int': 810} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 810} |
| `boundedLogPssKb` | {'int': 810} |
| `boxNodeOtherPssKb` | {'int': 810} |
| `boxSystemPssKb` | {'int': 810} |
| `cookiePersistPssKb` | {'int': 810} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 810} |
| `desktopOtherPssKb` | {'int': 810} |
| `egressTunnelPssKb` | {'int': 810} |
| `execDaemonPrimaryPssKb` | {'int': 810} |
| `execDaemonWindowProcesses` | {'int': 810} |
| `execDaemonWindowPssKb` | {'int': 810} |
| `exitWatchPssKb` | {'int': 810} |
| `kind` | {'str': 810} |
| `memoryTuning` | {'bool': 810} |
| `memoryWatchPssKb` | {'int': 810} |
| `picomPssKb` | {'int': 810} |
| `playwrightServerPssKb` | {'int': 810} |
| `playwrightWorkerPssKb` | {'int': 810} |
| `sandHostPssKb` | {'int': 810} |
| `sessionSyncPssKb` | {'int': 810} |
| `storeFusePssKb` | {'int': 810} |
| `supervisorPssKb` | {'int': 810} |
| `systemdJournaldPssKb` | {'int': 810} |
| `systemdOtherPssKb` | {'int': 810} |
| `trustAnchorsPssKb` | {'int': 810} |
| `uaGovernorPssKb` | {'int': 810} |
| `unrecognizedNodeProcesses` | {'int': 810} |
| `unrecognizedNodePssKb` | {'int': 810} |
| `unrecognizedOtherPssKb` | {'int': 810} |
| `webBotAuthPssKb` | {'int': 810} |
| `websockifyPssKb` | {'int': 810} |
| `windowRouterPssKb` | {'int': 810} |
| `x11vncPssKb` | {'int': 810} |
| `xfcePanelPssKb` | {'int': 810} |
| `xfwm4PssKb` | {'int': 810} |
| `xvfbPssKb` | {'int': 810} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 162} |
| `kind` | {'str': 162} |
| `source` | {'str': 162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=810 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
