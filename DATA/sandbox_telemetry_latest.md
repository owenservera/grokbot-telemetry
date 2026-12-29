# sandbox_telemetry_parse — 2026-12-30 00:24:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2282200 lines=3244
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1473 |
| `process_role_sample` | 1473 |
| `store_fuse_start` | 290 |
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
| `chromeBrowserPssKb` | {'int': 1473} |
| `chromeGpuPssKb` | {'int': 1473} |
| `chromeOtherPssKb` | {'int': 1473} |
| `chromeProcesses` | {'int': 1473} |
| `chromeProfiles` | {'int': 1473} |
| `chromeRendererMaxPssKb` | {'int': 1473} |
| `chromeRendererPssKb` | {'int': 1473} |
| `chromeRenderers` | {'int': 1473} |
| `chromeTabs` | {'int': 1473} |
| `chromeTabsProbedProfiles` | {'int': 1473} |
| `chromeUtilityPssKb` | {'int': 1473} |
| `desktopPssKb` | {'int': 1473} |
| `hostPssKb` | {'int': 1473} |
| `initMode` | {'str': 1473} |
| `kind` | {'str': 1473} |
| `memAvailableKb` | {'int': 1473} |
| `memTotalKb` | {'int': 1473} |
| `memoryTuning` | {'bool': 1473} |
| `otherPssKb` | {'int': 1473} |
| `processes` | {'int': 1473} |
| `pssFallbackProcesses` | {'int': 1473} |
| `pssShmemKb` | {'int': 1473} |
| `shmemKb` | {'int': 1473} |
| `systemdProcesses` | {'int': 1473} |
| `systemdPssKb` | {'int': 1473} |
| `tmpfsDevShmKb` | {'int': 1473} |
| `tmpfsOtherKb` | {'int': 1473} |
| `tmpfsRunKb` | {'int': 1473} |
| `tmpfsRunUserKb` | {'int': 1473} |
| `tmpfsTailnetKb` | {'int': 1473} |
| `tmpfsTotalUsedKb` | {'int': 1473} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1473} |
| `boundedLogPssKb` | {'int': 1473} |
| `boxNodeOtherPssKb` | {'int': 1473} |
| `boxSystemPssKb` | {'int': 1473} |
| `cookiePersistPssKb` | {'int': 1473} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1473} |
| `desktopOtherPssKb` | {'int': 1473} |
| `egressTunnelPssKb` | {'int': 1473} |
| `execDaemonPrimaryPssKb` | {'int': 1473} |
| `execDaemonWindowProcesses` | {'int': 1473} |
| `execDaemonWindowPssKb` | {'int': 1473} |
| `exitWatchPssKb` | {'int': 1473} |
| `kind` | {'str': 1473} |
| `memoryTuning` | {'bool': 1473} |
| `memoryWatchPssKb` | {'int': 1473} |
| `picomPssKb` | {'int': 1473} |
| `playwrightServerPssKb` | {'int': 1473} |
| `playwrightWorkerPssKb` | {'int': 1473} |
| `sandHostPssKb` | {'int': 1473} |
| `sessionSyncPssKb` | {'int': 1473} |
| `storeFusePssKb` | {'int': 1473} |
| `supervisorPssKb` | {'int': 1473} |
| `systemdJournaldPssKb` | {'int': 1473} |
| `systemdOtherPssKb` | {'int': 1473} |
| `trustAnchorsPssKb` | {'int': 1473} |
| `uaGovernorPssKb` | {'int': 1473} |
| `unrecognizedNodeProcesses` | {'int': 1473} |
| `unrecognizedNodePssKb` | {'int': 1473} |
| `unrecognizedOtherPssKb` | {'int': 1473} |
| `webBotAuthPssKb` | {'int': 1473} |
| `websockifyPssKb` | {'int': 1473} |
| `windowRouterPssKb` | {'int': 1473} |
| `x11vncPssKb` | {'int': 1473} |
| `xfcePanelPssKb` | {'int': 1473} |
| `xfwm4PssKb` | {'int': 1473} |
| `xvfbPssKb` | {'int': 1473} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 290} |
| `kind` | {'str': 290} |
| `source` | {'str': 290} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1473 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
