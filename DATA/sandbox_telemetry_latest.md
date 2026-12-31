# sandbox_telemetry_parse — 2026-12-31 17:04:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4948366 lines=7048
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3193 |
| `process_role_sample` | 3193 |
| `store_fuse_start` | 650 |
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
| `chromeBrowserPssKb` | {'int': 3193} |
| `chromeGpuPssKb` | {'int': 3193} |
| `chromeOtherPssKb` | {'int': 3193} |
| `chromeProcesses` | {'int': 3193} |
| `chromeProfiles` | {'int': 3193} |
| `chromeRendererMaxPssKb` | {'int': 3193} |
| `chromeRendererPssKb` | {'int': 3193} |
| `chromeRenderers` | {'int': 3193} |
| `chromeTabs` | {'int': 3193} |
| `chromeTabsProbedProfiles` | {'int': 3193} |
| `chromeUtilityPssKb` | {'int': 3193} |
| `desktopPssKb` | {'int': 3193} |
| `hostPssKb` | {'int': 3193} |
| `initMode` | {'str': 3193} |
| `kind` | {'str': 3193} |
| `memAvailableKb` | {'int': 3193} |
| `memTotalKb` | {'int': 3193} |
| `memoryTuning` | {'bool': 3193} |
| `otherPssKb` | {'int': 3193} |
| `processes` | {'int': 3193} |
| `pssFallbackProcesses` | {'int': 3193} |
| `pssShmemKb` | {'int': 3193} |
| `shmemKb` | {'int': 3193} |
| `systemdProcesses` | {'int': 3193} |
| `systemdPssKb` | {'int': 3193} |
| `tmpfsDevShmKb` | {'int': 3193} |
| `tmpfsOtherKb` | {'int': 3193} |
| `tmpfsRunKb` | {'int': 3193} |
| `tmpfsRunUserKb` | {'int': 3193} |
| `tmpfsTailnetKb` | {'int': 3193} |
| `tmpfsTotalUsedKb` | {'int': 3193} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3193} |
| `boundedLogPssKb` | {'int': 3193} |
| `boxNodeOtherPssKb` | {'int': 3193} |
| `boxSystemPssKb` | {'int': 3193} |
| `cookiePersistPssKb` | {'int': 3193} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3193} |
| `desktopOtherPssKb` | {'int': 3193} |
| `egressTunnelPssKb` | {'int': 3193} |
| `execDaemonPrimaryPssKb` | {'int': 3193} |
| `execDaemonWindowProcesses` | {'int': 3193} |
| `execDaemonWindowPssKb` | {'int': 3193} |
| `exitWatchPssKb` | {'int': 3193} |
| `kind` | {'str': 3193} |
| `memoryTuning` | {'bool': 3193} |
| `memoryWatchPssKb` | {'int': 3193} |
| `picomPssKb` | {'int': 3193} |
| `playwrightServerPssKb` | {'int': 3193} |
| `playwrightWorkerPssKb` | {'int': 3193} |
| `sandHostPssKb` | {'int': 3193} |
| `sessionSyncPssKb` | {'int': 3193} |
| `storeFusePssKb` | {'int': 3193} |
| `supervisorPssKb` | {'int': 3193} |
| `systemdJournaldPssKb` | {'int': 3193} |
| `systemdOtherPssKb` | {'int': 3193} |
| `trustAnchorsPssKb` | {'int': 3193} |
| `uaGovernorPssKb` | {'int': 3193} |
| `unrecognizedNodeProcesses` | {'int': 3193} |
| `unrecognizedNodePssKb` | {'int': 3193} |
| `unrecognizedOtherPssKb` | {'int': 3193} |
| `webBotAuthPssKb` | {'int': 3193} |
| `websockifyPssKb` | {'int': 3193} |
| `windowRouterPssKb` | {'int': 3193} |
| `x11vncPssKb` | {'int': 3193} |
| `xfcePanelPssKb` | {'int': 3193} |
| `xfwm4PssKb` | {'int': 3193} |
| `xvfbPssKb` | {'int': 3193} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 650} |
| `kind` | {'str': 650} |
| `source` | {'str': 650} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3193 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
