# sandbox_telemetry_parse — 2026-12-28 21:59:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=510616 lines=736
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 329 |
| `process_role_sample` | 329 |
| `store_fuse_start` | 70 |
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
| `chromeBrowserPssKb` | {'int': 329} |
| `chromeGpuPssKb` | {'int': 329} |
| `chromeOtherPssKb` | {'int': 329} |
| `chromeProcesses` | {'int': 329} |
| `chromeProfiles` | {'int': 329} |
| `chromeRendererMaxPssKb` | {'int': 329} |
| `chromeRendererPssKb` | {'int': 329} |
| `chromeRenderers` | {'int': 329} |
| `chromeTabs` | {'int': 329} |
| `chromeTabsProbedProfiles` | {'int': 329} |
| `chromeUtilityPssKb` | {'int': 329} |
| `desktopPssKb` | {'int': 329} |
| `hostPssKb` | {'int': 329} |
| `initMode` | {'str': 329} |
| `kind` | {'str': 329} |
| `memAvailableKb` | {'int': 329} |
| `memTotalKb` | {'int': 329} |
| `memoryTuning` | {'bool': 329} |
| `otherPssKb` | {'int': 329} |
| `processes` | {'int': 329} |
| `pssFallbackProcesses` | {'int': 329} |
| `pssShmemKb` | {'int': 329} |
| `shmemKb` | {'int': 329} |
| `systemdProcesses` | {'int': 329} |
| `systemdPssKb` | {'int': 329} |
| `tmpfsDevShmKb` | {'int': 329} |
| `tmpfsOtherKb` | {'int': 329} |
| `tmpfsRunKb` | {'int': 329} |
| `tmpfsRunUserKb` | {'int': 329} |
| `tmpfsTailnetKb` | {'int': 329} |
| `tmpfsTotalUsedKb` | {'int': 329} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 329} |
| `boundedLogPssKb` | {'int': 329} |
| `boxNodeOtherPssKb` | {'int': 329} |
| `boxSystemPssKb` | {'int': 329} |
| `cookiePersistPssKb` | {'int': 329} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 329} |
| `desktopOtherPssKb` | {'int': 329} |
| `egressTunnelPssKb` | {'int': 329} |
| `execDaemonPrimaryPssKb` | {'int': 329} |
| `execDaemonWindowProcesses` | {'int': 329} |
| `execDaemonWindowPssKb` | {'int': 329} |
| `exitWatchPssKb` | {'int': 329} |
| `kind` | {'str': 329} |
| `memoryTuning` | {'bool': 329} |
| `memoryWatchPssKb` | {'int': 329} |
| `picomPssKb` | {'int': 329} |
| `playwrightServerPssKb` | {'int': 329} |
| `playwrightWorkerPssKb` | {'int': 329} |
| `sandHostPssKb` | {'int': 329} |
| `sessionSyncPssKb` | {'int': 329} |
| `storeFusePssKb` | {'int': 329} |
| `supervisorPssKb` | {'int': 329} |
| `systemdJournaldPssKb` | {'int': 329} |
| `systemdOtherPssKb` | {'int': 329} |
| `trustAnchorsPssKb` | {'int': 329} |
| `uaGovernorPssKb` | {'int': 329} |
| `unrecognizedNodeProcesses` | {'int': 329} |
| `unrecognizedNodePssKb` | {'int': 329} |
| `unrecognizedOtherPssKb` | {'int': 329} |
| `webBotAuthPssKb` | {'int': 329} |
| `websockifyPssKb` | {'int': 329} |
| `windowRouterPssKb` | {'int': 329} |
| `x11vncPssKb` | {'int': 329} |
| `xfcePanelPssKb` | {'int': 329} |
| `xfwm4PssKb` | {'int': 329} |
| `xvfbPssKb` | {'int': 329} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 70} |
| `kind` | {'str': 70} |
| `source` | {'str': 70} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=329 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
