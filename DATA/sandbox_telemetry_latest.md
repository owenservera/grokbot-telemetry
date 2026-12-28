# sandbox_telemetry_parse — 2026-12-28 23:55:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=654658 lines=940
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 422 |
| `process_role_sample` | 422 |
| `store_fuse_start` | 88 |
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
| `chromeBrowserPssKb` | {'int': 422} |
| `chromeGpuPssKb` | {'int': 422} |
| `chromeOtherPssKb` | {'int': 422} |
| `chromeProcesses` | {'int': 422} |
| `chromeProfiles` | {'int': 422} |
| `chromeRendererMaxPssKb` | {'int': 422} |
| `chromeRendererPssKb` | {'int': 422} |
| `chromeRenderers` | {'int': 422} |
| `chromeTabs` | {'int': 422} |
| `chromeTabsProbedProfiles` | {'int': 422} |
| `chromeUtilityPssKb` | {'int': 422} |
| `desktopPssKb` | {'int': 422} |
| `hostPssKb` | {'int': 422} |
| `initMode` | {'str': 422} |
| `kind` | {'str': 422} |
| `memAvailableKb` | {'int': 422} |
| `memTotalKb` | {'int': 422} |
| `memoryTuning` | {'bool': 422} |
| `otherPssKb` | {'int': 422} |
| `processes` | {'int': 422} |
| `pssFallbackProcesses` | {'int': 422} |
| `pssShmemKb` | {'int': 422} |
| `shmemKb` | {'int': 422} |
| `systemdProcesses` | {'int': 422} |
| `systemdPssKb` | {'int': 422} |
| `tmpfsDevShmKb` | {'int': 422} |
| `tmpfsOtherKb` | {'int': 422} |
| `tmpfsRunKb` | {'int': 422} |
| `tmpfsRunUserKb` | {'int': 422} |
| `tmpfsTailnetKb` | {'int': 422} |
| `tmpfsTotalUsedKb` | {'int': 422} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 422} |
| `boundedLogPssKb` | {'int': 422} |
| `boxNodeOtherPssKb` | {'int': 422} |
| `boxSystemPssKb` | {'int': 422} |
| `cookiePersistPssKb` | {'int': 422} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 422} |
| `desktopOtherPssKb` | {'int': 422} |
| `egressTunnelPssKb` | {'int': 422} |
| `execDaemonPrimaryPssKb` | {'int': 422} |
| `execDaemonWindowProcesses` | {'int': 422} |
| `execDaemonWindowPssKb` | {'int': 422} |
| `exitWatchPssKb` | {'int': 422} |
| `kind` | {'str': 422} |
| `memoryTuning` | {'bool': 422} |
| `memoryWatchPssKb` | {'int': 422} |
| `picomPssKb` | {'int': 422} |
| `playwrightServerPssKb` | {'int': 422} |
| `playwrightWorkerPssKb` | {'int': 422} |
| `sandHostPssKb` | {'int': 422} |
| `sessionSyncPssKb` | {'int': 422} |
| `storeFusePssKb` | {'int': 422} |
| `supervisorPssKb` | {'int': 422} |
| `systemdJournaldPssKb` | {'int': 422} |
| `systemdOtherPssKb` | {'int': 422} |
| `trustAnchorsPssKb` | {'int': 422} |
| `uaGovernorPssKb` | {'int': 422} |
| `unrecognizedNodeProcesses` | {'int': 422} |
| `unrecognizedNodePssKb` | {'int': 422} |
| `unrecognizedOtherPssKb` | {'int': 422} |
| `webBotAuthPssKb` | {'int': 422} |
| `websockifyPssKb` | {'int': 422} |
| `windowRouterPssKb` | {'int': 422} |
| `x11vncPssKb` | {'int': 422} |
| `xfcePanelPssKb` | {'int': 422} |
| `xfwm4PssKb` | {'int': 422} |
| `xvfbPssKb` | {'int': 422} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 88} |
| `kind` | {'str': 88} |
| `source` | {'str': 88} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=422 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
