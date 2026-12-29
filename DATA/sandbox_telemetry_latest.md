# sandbox_telemetry_parse — 2026-12-29 19:49:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1981613 lines=2817
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1279 |
| `process_role_sample` | 1279 |
| `store_fuse_start` | 251 |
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
| `chromeBrowserPssKb` | {'int': 1279} |
| `chromeGpuPssKb` | {'int': 1279} |
| `chromeOtherPssKb` | {'int': 1279} |
| `chromeProcesses` | {'int': 1279} |
| `chromeProfiles` | {'int': 1279} |
| `chromeRendererMaxPssKb` | {'int': 1279} |
| `chromeRendererPssKb` | {'int': 1279} |
| `chromeRenderers` | {'int': 1279} |
| `chromeTabs` | {'int': 1279} |
| `chromeTabsProbedProfiles` | {'int': 1279} |
| `chromeUtilityPssKb` | {'int': 1279} |
| `desktopPssKb` | {'int': 1279} |
| `hostPssKb` | {'int': 1279} |
| `initMode` | {'str': 1279} |
| `kind` | {'str': 1279} |
| `memAvailableKb` | {'int': 1279} |
| `memTotalKb` | {'int': 1279} |
| `memoryTuning` | {'bool': 1279} |
| `otherPssKb` | {'int': 1279} |
| `processes` | {'int': 1279} |
| `pssFallbackProcesses` | {'int': 1279} |
| `pssShmemKb` | {'int': 1279} |
| `shmemKb` | {'int': 1279} |
| `systemdProcesses` | {'int': 1279} |
| `systemdPssKb` | {'int': 1279} |
| `tmpfsDevShmKb` | {'int': 1279} |
| `tmpfsOtherKb` | {'int': 1279} |
| `tmpfsRunKb` | {'int': 1279} |
| `tmpfsRunUserKb` | {'int': 1279} |
| `tmpfsTailnetKb` | {'int': 1279} |
| `tmpfsTotalUsedKb` | {'int': 1279} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1279} |
| `boundedLogPssKb` | {'int': 1279} |
| `boxNodeOtherPssKb` | {'int': 1279} |
| `boxSystemPssKb` | {'int': 1279} |
| `cookiePersistPssKb` | {'int': 1279} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1279} |
| `desktopOtherPssKb` | {'int': 1279} |
| `egressTunnelPssKb` | {'int': 1279} |
| `execDaemonPrimaryPssKb` | {'int': 1279} |
| `execDaemonWindowProcesses` | {'int': 1279} |
| `execDaemonWindowPssKb` | {'int': 1279} |
| `exitWatchPssKb` | {'int': 1279} |
| `kind` | {'str': 1279} |
| `memoryTuning` | {'bool': 1279} |
| `memoryWatchPssKb` | {'int': 1279} |
| `picomPssKb` | {'int': 1279} |
| `playwrightServerPssKb` | {'int': 1279} |
| `playwrightWorkerPssKb` | {'int': 1279} |
| `sandHostPssKb` | {'int': 1279} |
| `sessionSyncPssKb` | {'int': 1279} |
| `storeFusePssKb` | {'int': 1279} |
| `supervisorPssKb` | {'int': 1279} |
| `systemdJournaldPssKb` | {'int': 1279} |
| `systemdOtherPssKb` | {'int': 1279} |
| `trustAnchorsPssKb` | {'int': 1279} |
| `uaGovernorPssKb` | {'int': 1279} |
| `unrecognizedNodeProcesses` | {'int': 1279} |
| `unrecognizedNodePssKb` | {'int': 1279} |
| `unrecognizedOtherPssKb` | {'int': 1279} |
| `webBotAuthPssKb` | {'int': 1279} |
| `websockifyPssKb` | {'int': 1279} |
| `windowRouterPssKb` | {'int': 1279} |
| `x11vncPssKb` | {'int': 1279} |
| `xfcePanelPssKb` | {'int': 1279} |
| `xfwm4PssKb` | {'int': 1279} |
| `xvfbPssKb` | {'int': 1279} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 251} |
| `kind` | {'str': 251} |
| `source` | {'str': 251} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1279 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
