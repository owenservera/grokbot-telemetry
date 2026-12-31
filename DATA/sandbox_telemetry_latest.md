# sandbox_telemetry_parse — 2026-12-31 06:23:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4264313 lines=6066
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2752 |
| `process_role_sample` | 2752 |
| `store_fuse_start` | 550 |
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
| `chromeBrowserPssKb` | {'int': 2752} |
| `chromeGpuPssKb` | {'int': 2752} |
| `chromeOtherPssKb` | {'int': 2752} |
| `chromeProcesses` | {'int': 2752} |
| `chromeProfiles` | {'int': 2752} |
| `chromeRendererMaxPssKb` | {'int': 2752} |
| `chromeRendererPssKb` | {'int': 2752} |
| `chromeRenderers` | {'int': 2752} |
| `chromeTabs` | {'int': 2752} |
| `chromeTabsProbedProfiles` | {'int': 2752} |
| `chromeUtilityPssKb` | {'int': 2752} |
| `desktopPssKb` | {'int': 2752} |
| `hostPssKb` | {'int': 2752} |
| `initMode` | {'str': 2752} |
| `kind` | {'str': 2752} |
| `memAvailableKb` | {'int': 2752} |
| `memTotalKb` | {'int': 2752} |
| `memoryTuning` | {'bool': 2752} |
| `otherPssKb` | {'int': 2752} |
| `processes` | {'int': 2752} |
| `pssFallbackProcesses` | {'int': 2752} |
| `pssShmemKb` | {'int': 2752} |
| `shmemKb` | {'int': 2752} |
| `systemdProcesses` | {'int': 2752} |
| `systemdPssKb` | {'int': 2752} |
| `tmpfsDevShmKb` | {'int': 2752} |
| `tmpfsOtherKb` | {'int': 2752} |
| `tmpfsRunKb` | {'int': 2752} |
| `tmpfsRunUserKb` | {'int': 2752} |
| `tmpfsTailnetKb` | {'int': 2752} |
| `tmpfsTotalUsedKb` | {'int': 2752} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2752} |
| `boundedLogPssKb` | {'int': 2752} |
| `boxNodeOtherPssKb` | {'int': 2752} |
| `boxSystemPssKb` | {'int': 2752} |
| `cookiePersistPssKb` | {'int': 2752} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2752} |
| `desktopOtherPssKb` | {'int': 2752} |
| `egressTunnelPssKb` | {'int': 2752} |
| `execDaemonPrimaryPssKb` | {'int': 2752} |
| `execDaemonWindowProcesses` | {'int': 2752} |
| `execDaemonWindowPssKb` | {'int': 2752} |
| `exitWatchPssKb` | {'int': 2752} |
| `kind` | {'str': 2752} |
| `memoryTuning` | {'bool': 2752} |
| `memoryWatchPssKb` | {'int': 2752} |
| `picomPssKb` | {'int': 2752} |
| `playwrightServerPssKb` | {'int': 2752} |
| `playwrightWorkerPssKb` | {'int': 2752} |
| `sandHostPssKb` | {'int': 2752} |
| `sessionSyncPssKb` | {'int': 2752} |
| `storeFusePssKb` | {'int': 2752} |
| `supervisorPssKb` | {'int': 2752} |
| `systemdJournaldPssKb` | {'int': 2752} |
| `systemdOtherPssKb` | {'int': 2752} |
| `trustAnchorsPssKb` | {'int': 2752} |
| `uaGovernorPssKb` | {'int': 2752} |
| `unrecognizedNodeProcesses` | {'int': 2752} |
| `unrecognizedNodePssKb` | {'int': 2752} |
| `unrecognizedOtherPssKb` | {'int': 2752} |
| `webBotAuthPssKb` | {'int': 2752} |
| `websockifyPssKb` | {'int': 2752} |
| `windowRouterPssKb` | {'int': 2752} |
| `x11vncPssKb` | {'int': 2752} |
| `xfcePanelPssKb` | {'int': 2752} |
| `xfwm4PssKb` | {'int': 2752} |
| `xvfbPssKb` | {'int': 2752} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 550} |
| `kind` | {'str': 550} |
| `source` | {'str': 550} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2752 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
