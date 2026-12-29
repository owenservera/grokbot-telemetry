# sandbox_telemetry_parse — 2026-12-29 22:42:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2170681 lines=3086
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1401 |
| `process_role_sample` | 1401 |
| `store_fuse_start` | 276 |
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
| `chromeBrowserPssKb` | {'int': 1401} |
| `chromeGpuPssKb` | {'int': 1401} |
| `chromeOtherPssKb` | {'int': 1401} |
| `chromeProcesses` | {'int': 1401} |
| `chromeProfiles` | {'int': 1401} |
| `chromeRendererMaxPssKb` | {'int': 1401} |
| `chromeRendererPssKb` | {'int': 1401} |
| `chromeRenderers` | {'int': 1401} |
| `chromeTabs` | {'int': 1401} |
| `chromeTabsProbedProfiles` | {'int': 1401} |
| `chromeUtilityPssKb` | {'int': 1401} |
| `desktopPssKb` | {'int': 1401} |
| `hostPssKb` | {'int': 1401} |
| `initMode` | {'str': 1401} |
| `kind` | {'str': 1401} |
| `memAvailableKb` | {'int': 1401} |
| `memTotalKb` | {'int': 1401} |
| `memoryTuning` | {'bool': 1401} |
| `otherPssKb` | {'int': 1401} |
| `processes` | {'int': 1401} |
| `pssFallbackProcesses` | {'int': 1401} |
| `pssShmemKb` | {'int': 1401} |
| `shmemKb` | {'int': 1401} |
| `systemdProcesses` | {'int': 1401} |
| `systemdPssKb` | {'int': 1401} |
| `tmpfsDevShmKb` | {'int': 1401} |
| `tmpfsOtherKb` | {'int': 1401} |
| `tmpfsRunKb` | {'int': 1401} |
| `tmpfsRunUserKb` | {'int': 1401} |
| `tmpfsTailnetKb` | {'int': 1401} |
| `tmpfsTotalUsedKb` | {'int': 1401} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1401} |
| `boundedLogPssKb` | {'int': 1401} |
| `boxNodeOtherPssKb` | {'int': 1401} |
| `boxSystemPssKb` | {'int': 1401} |
| `cookiePersistPssKb` | {'int': 1401} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1401} |
| `desktopOtherPssKb` | {'int': 1401} |
| `egressTunnelPssKb` | {'int': 1401} |
| `execDaemonPrimaryPssKb` | {'int': 1401} |
| `execDaemonWindowProcesses` | {'int': 1401} |
| `execDaemonWindowPssKb` | {'int': 1401} |
| `exitWatchPssKb` | {'int': 1401} |
| `kind` | {'str': 1401} |
| `memoryTuning` | {'bool': 1401} |
| `memoryWatchPssKb` | {'int': 1401} |
| `picomPssKb` | {'int': 1401} |
| `playwrightServerPssKb` | {'int': 1401} |
| `playwrightWorkerPssKb` | {'int': 1401} |
| `sandHostPssKb` | {'int': 1401} |
| `sessionSyncPssKb` | {'int': 1401} |
| `storeFusePssKb` | {'int': 1401} |
| `supervisorPssKb` | {'int': 1401} |
| `systemdJournaldPssKb` | {'int': 1401} |
| `systemdOtherPssKb` | {'int': 1401} |
| `trustAnchorsPssKb` | {'int': 1401} |
| `uaGovernorPssKb` | {'int': 1401} |
| `unrecognizedNodeProcesses` | {'int': 1401} |
| `unrecognizedNodePssKb` | {'int': 1401} |
| `unrecognizedOtherPssKb` | {'int': 1401} |
| `webBotAuthPssKb` | {'int': 1401} |
| `websockifyPssKb` | {'int': 1401} |
| `windowRouterPssKb` | {'int': 1401} |
| `x11vncPssKb` | {'int': 1401} |
| `xfcePanelPssKb` | {'int': 1401} |
| `xfwm4PssKb` | {'int': 1401} |
| `xvfbPssKb` | {'int': 1401} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 276} |
| `kind` | {'str': 276} |
| `source` | {'str': 276} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1401 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
