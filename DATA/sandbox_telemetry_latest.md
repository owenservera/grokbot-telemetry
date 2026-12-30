# sandbox_telemetry_parse — 2026-12-30 20:26:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3608306 lines=5127
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2329 |
| `process_role_sample` | 2329 |
| `store_fuse_start` | 459 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2329} |
| `chromeGpuPssKb` | {'int': 2329} |
| `chromeOtherPssKb` | {'int': 2329} |
| `chromeProcesses` | {'int': 2329} |
| `chromeProfiles` | {'int': 2329} |
| `chromeRendererMaxPssKb` | {'int': 2329} |
| `chromeRendererPssKb` | {'int': 2329} |
| `chromeRenderers` | {'int': 2329} |
| `chromeTabs` | {'int': 2329} |
| `chromeTabsProbedProfiles` | {'int': 2329} |
| `chromeUtilityPssKb` | {'int': 2329} |
| `desktopPssKb` | {'int': 2329} |
| `hostPssKb` | {'int': 2329} |
| `initMode` | {'str': 2329} |
| `kind` | {'str': 2329} |
| `memAvailableKb` | {'int': 2329} |
| `memTotalKb` | {'int': 2329} |
| `memoryTuning` | {'bool': 2329} |
| `otherPssKb` | {'int': 2329} |
| `processes` | {'int': 2329} |
| `pssFallbackProcesses` | {'int': 2329} |
| `pssShmemKb` | {'int': 2329} |
| `shmemKb` | {'int': 2329} |
| `systemdProcesses` | {'int': 2329} |
| `systemdPssKb` | {'int': 2329} |
| `tmpfsDevShmKb` | {'int': 2329} |
| `tmpfsOtherKb` | {'int': 2329} |
| `tmpfsRunKb` | {'int': 2329} |
| `tmpfsRunUserKb` | {'int': 2329} |
| `tmpfsTailnetKb` | {'int': 2329} |
| `tmpfsTotalUsedKb` | {'int': 2329} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2329} |
| `boundedLogPssKb` | {'int': 2329} |
| `boxNodeOtherPssKb` | {'int': 2329} |
| `boxSystemPssKb` | {'int': 2329} |
| `cookiePersistPssKb` | {'int': 2329} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2329} |
| `desktopOtherPssKb` | {'int': 2329} |
| `egressTunnelPssKb` | {'int': 2329} |
| `execDaemonPrimaryPssKb` | {'int': 2329} |
| `execDaemonWindowProcesses` | {'int': 2329} |
| `execDaemonWindowPssKb` | {'int': 2329} |
| `exitWatchPssKb` | {'int': 2329} |
| `kind` | {'str': 2329} |
| `memoryTuning` | {'bool': 2329} |
| `memoryWatchPssKb` | {'int': 2329} |
| `picomPssKb` | {'int': 2329} |
| `playwrightServerPssKb` | {'int': 2329} |
| `playwrightWorkerPssKb` | {'int': 2329} |
| `sandHostPssKb` | {'int': 2329} |
| `sessionSyncPssKb` | {'int': 2329} |
| `storeFusePssKb` | {'int': 2329} |
| `supervisorPssKb` | {'int': 2329} |
| `systemdJournaldPssKb` | {'int': 2329} |
| `systemdOtherPssKb` | {'int': 2329} |
| `trustAnchorsPssKb` | {'int': 2329} |
| `uaGovernorPssKb` | {'int': 2329} |
| `unrecognizedNodeProcesses` | {'int': 2329} |
| `unrecognizedNodePssKb` | {'int': 2329} |
| `unrecognizedOtherPssKb` | {'int': 2329} |
| `webBotAuthPssKb` | {'int': 2329} |
| `websockifyPssKb` | {'int': 2329} |
| `windowRouterPssKb` | {'int': 2329} |
| `x11vncPssKb` | {'int': 2329} |
| `xfcePanelPssKb` | {'int': 2329} |
| `xfwm4PssKb` | {'int': 2329} |
| `xvfbPssKb` | {'int': 2329} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 459} |
| `kind` | {'str': 459} |
| `source` | {'str': 459} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2329 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
