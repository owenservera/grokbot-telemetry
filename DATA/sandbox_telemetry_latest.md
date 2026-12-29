# sandbox_telemetry_parse — 2026-12-29 22:12:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2139635 lines=3041
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1381 |
| `process_role_sample` | 1381 |
| `store_fuse_start` | 271 |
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
| `chromeBrowserPssKb` | {'int': 1381} |
| `chromeGpuPssKb` | {'int': 1381} |
| `chromeOtherPssKb` | {'int': 1381} |
| `chromeProcesses` | {'int': 1381} |
| `chromeProfiles` | {'int': 1381} |
| `chromeRendererMaxPssKb` | {'int': 1381} |
| `chromeRendererPssKb` | {'int': 1381} |
| `chromeRenderers` | {'int': 1381} |
| `chromeTabs` | {'int': 1381} |
| `chromeTabsProbedProfiles` | {'int': 1381} |
| `chromeUtilityPssKb` | {'int': 1381} |
| `desktopPssKb` | {'int': 1381} |
| `hostPssKb` | {'int': 1381} |
| `initMode` | {'str': 1381} |
| `kind` | {'str': 1381} |
| `memAvailableKb` | {'int': 1381} |
| `memTotalKb` | {'int': 1381} |
| `memoryTuning` | {'bool': 1381} |
| `otherPssKb` | {'int': 1381} |
| `processes` | {'int': 1381} |
| `pssFallbackProcesses` | {'int': 1381} |
| `pssShmemKb` | {'int': 1381} |
| `shmemKb` | {'int': 1381} |
| `systemdProcesses` | {'int': 1381} |
| `systemdPssKb` | {'int': 1381} |
| `tmpfsDevShmKb` | {'int': 1381} |
| `tmpfsOtherKb` | {'int': 1381} |
| `tmpfsRunKb` | {'int': 1381} |
| `tmpfsRunUserKb` | {'int': 1381} |
| `tmpfsTailnetKb` | {'int': 1381} |
| `tmpfsTotalUsedKb` | {'int': 1381} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1381} |
| `boundedLogPssKb` | {'int': 1381} |
| `boxNodeOtherPssKb` | {'int': 1381} |
| `boxSystemPssKb` | {'int': 1381} |
| `cookiePersistPssKb` | {'int': 1381} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1381} |
| `desktopOtherPssKb` | {'int': 1381} |
| `egressTunnelPssKb` | {'int': 1381} |
| `execDaemonPrimaryPssKb` | {'int': 1381} |
| `execDaemonWindowProcesses` | {'int': 1381} |
| `execDaemonWindowPssKb` | {'int': 1381} |
| `exitWatchPssKb` | {'int': 1381} |
| `kind` | {'str': 1381} |
| `memoryTuning` | {'bool': 1381} |
| `memoryWatchPssKb` | {'int': 1381} |
| `picomPssKb` | {'int': 1381} |
| `playwrightServerPssKb` | {'int': 1381} |
| `playwrightWorkerPssKb` | {'int': 1381} |
| `sandHostPssKb` | {'int': 1381} |
| `sessionSyncPssKb` | {'int': 1381} |
| `storeFusePssKb` | {'int': 1381} |
| `supervisorPssKb` | {'int': 1381} |
| `systemdJournaldPssKb` | {'int': 1381} |
| `systemdOtherPssKb` | {'int': 1381} |
| `trustAnchorsPssKb` | {'int': 1381} |
| `uaGovernorPssKb` | {'int': 1381} |
| `unrecognizedNodeProcesses` | {'int': 1381} |
| `unrecognizedNodePssKb` | {'int': 1381} |
| `unrecognizedOtherPssKb` | {'int': 1381} |
| `webBotAuthPssKb` | {'int': 1381} |
| `websockifyPssKb` | {'int': 1381} |
| `windowRouterPssKb` | {'int': 1381} |
| `x11vncPssKb` | {'int': 1381} |
| `xfcePanelPssKb` | {'int': 1381} |
| `xfwm4PssKb` | {'int': 1381} |
| `xvfbPssKb` | {'int': 1381} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 271} |
| `kind` | {'str': 271} |
| `source` | {'str': 271} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1381 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
