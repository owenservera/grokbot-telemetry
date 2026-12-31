# sandbox_telemetry_parse — 2026-12-31 09:57:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4476971 lines=6373
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2889 |
| `process_role_sample` | 2889 |
| `store_fuse_start` | 583 |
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
| `chromeBrowserPssKb` | {'int': 2889} |
| `chromeGpuPssKb` | {'int': 2889} |
| `chromeOtherPssKb` | {'int': 2889} |
| `chromeProcesses` | {'int': 2889} |
| `chromeProfiles` | {'int': 2889} |
| `chromeRendererMaxPssKb` | {'int': 2889} |
| `chromeRendererPssKb` | {'int': 2889} |
| `chromeRenderers` | {'int': 2889} |
| `chromeTabs` | {'int': 2889} |
| `chromeTabsProbedProfiles` | {'int': 2889} |
| `chromeUtilityPssKb` | {'int': 2889} |
| `desktopPssKb` | {'int': 2889} |
| `hostPssKb` | {'int': 2889} |
| `initMode` | {'str': 2889} |
| `kind` | {'str': 2889} |
| `memAvailableKb` | {'int': 2889} |
| `memTotalKb` | {'int': 2889} |
| `memoryTuning` | {'bool': 2889} |
| `otherPssKb` | {'int': 2889} |
| `processes` | {'int': 2889} |
| `pssFallbackProcesses` | {'int': 2889} |
| `pssShmemKb` | {'int': 2889} |
| `shmemKb` | {'int': 2889} |
| `systemdProcesses` | {'int': 2889} |
| `systemdPssKb` | {'int': 2889} |
| `tmpfsDevShmKb` | {'int': 2889} |
| `tmpfsOtherKb` | {'int': 2889} |
| `tmpfsRunKb` | {'int': 2889} |
| `tmpfsRunUserKb` | {'int': 2889} |
| `tmpfsTailnetKb` | {'int': 2889} |
| `tmpfsTotalUsedKb` | {'int': 2889} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2889} |
| `boundedLogPssKb` | {'int': 2889} |
| `boxNodeOtherPssKb` | {'int': 2889} |
| `boxSystemPssKb` | {'int': 2889} |
| `cookiePersistPssKb` | {'int': 2889} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2889} |
| `desktopOtherPssKb` | {'int': 2889} |
| `egressTunnelPssKb` | {'int': 2889} |
| `execDaemonPrimaryPssKb` | {'int': 2889} |
| `execDaemonWindowProcesses` | {'int': 2889} |
| `execDaemonWindowPssKb` | {'int': 2889} |
| `exitWatchPssKb` | {'int': 2889} |
| `kind` | {'str': 2889} |
| `memoryTuning` | {'bool': 2889} |
| `memoryWatchPssKb` | {'int': 2889} |
| `picomPssKb` | {'int': 2889} |
| `playwrightServerPssKb` | {'int': 2889} |
| `playwrightWorkerPssKb` | {'int': 2889} |
| `sandHostPssKb` | {'int': 2889} |
| `sessionSyncPssKb` | {'int': 2889} |
| `storeFusePssKb` | {'int': 2889} |
| `supervisorPssKb` | {'int': 2889} |
| `systemdJournaldPssKb` | {'int': 2889} |
| `systemdOtherPssKb` | {'int': 2889} |
| `trustAnchorsPssKb` | {'int': 2889} |
| `uaGovernorPssKb` | {'int': 2889} |
| `unrecognizedNodeProcesses` | {'int': 2889} |
| `unrecognizedNodePssKb` | {'int': 2889} |
| `unrecognizedOtherPssKb` | {'int': 2889} |
| `webBotAuthPssKb` | {'int': 2889} |
| `websockifyPssKb` | {'int': 2889} |
| `windowRouterPssKb` | {'int': 2889} |
| `x11vncPssKb` | {'int': 2889} |
| `xfcePanelPssKb` | {'int': 2889} |
| `xfwm4PssKb` | {'int': 2889} |
| `xvfbPssKb` | {'int': 2889} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 583} |
| `kind` | {'str': 583} |
| `source` | {'str': 583} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2889 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
