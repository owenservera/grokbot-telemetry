# sandbox_telemetry_parse — 2026-12-30 04:42:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2559631 lines=3639
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1652 |
| `process_role_sample` | 1652 |
| `store_fuse_start` | 327 |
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
| `chromeBrowserPssKb` | {'int': 1652} |
| `chromeGpuPssKb` | {'int': 1652} |
| `chromeOtherPssKb` | {'int': 1652} |
| `chromeProcesses` | {'int': 1652} |
| `chromeProfiles` | {'int': 1652} |
| `chromeRendererMaxPssKb` | {'int': 1652} |
| `chromeRendererPssKb` | {'int': 1652} |
| `chromeRenderers` | {'int': 1652} |
| `chromeTabs` | {'int': 1652} |
| `chromeTabsProbedProfiles` | {'int': 1652} |
| `chromeUtilityPssKb` | {'int': 1652} |
| `desktopPssKb` | {'int': 1652} |
| `hostPssKb` | {'int': 1652} |
| `initMode` | {'str': 1652} |
| `kind` | {'str': 1652} |
| `memAvailableKb` | {'int': 1652} |
| `memTotalKb` | {'int': 1652} |
| `memoryTuning` | {'bool': 1652} |
| `otherPssKb` | {'int': 1652} |
| `processes` | {'int': 1652} |
| `pssFallbackProcesses` | {'int': 1652} |
| `pssShmemKb` | {'int': 1652} |
| `shmemKb` | {'int': 1652} |
| `systemdProcesses` | {'int': 1652} |
| `systemdPssKb` | {'int': 1652} |
| `tmpfsDevShmKb` | {'int': 1652} |
| `tmpfsOtherKb` | {'int': 1652} |
| `tmpfsRunKb` | {'int': 1652} |
| `tmpfsRunUserKb` | {'int': 1652} |
| `tmpfsTailnetKb` | {'int': 1652} |
| `tmpfsTotalUsedKb` | {'int': 1652} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1652} |
| `boundedLogPssKb` | {'int': 1652} |
| `boxNodeOtherPssKb` | {'int': 1652} |
| `boxSystemPssKb` | {'int': 1652} |
| `cookiePersistPssKb` | {'int': 1652} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1652} |
| `desktopOtherPssKb` | {'int': 1652} |
| `egressTunnelPssKb` | {'int': 1652} |
| `execDaemonPrimaryPssKb` | {'int': 1652} |
| `execDaemonWindowProcesses` | {'int': 1652} |
| `execDaemonWindowPssKb` | {'int': 1652} |
| `exitWatchPssKb` | {'int': 1652} |
| `kind` | {'str': 1652} |
| `memoryTuning` | {'bool': 1652} |
| `memoryWatchPssKb` | {'int': 1652} |
| `picomPssKb` | {'int': 1652} |
| `playwrightServerPssKb` | {'int': 1652} |
| `playwrightWorkerPssKb` | {'int': 1652} |
| `sandHostPssKb` | {'int': 1652} |
| `sessionSyncPssKb` | {'int': 1652} |
| `storeFusePssKb` | {'int': 1652} |
| `supervisorPssKb` | {'int': 1652} |
| `systemdJournaldPssKb` | {'int': 1652} |
| `systemdOtherPssKb` | {'int': 1652} |
| `trustAnchorsPssKb` | {'int': 1652} |
| `uaGovernorPssKb` | {'int': 1652} |
| `unrecognizedNodeProcesses` | {'int': 1652} |
| `unrecognizedNodePssKb` | {'int': 1652} |
| `unrecognizedOtherPssKb` | {'int': 1652} |
| `webBotAuthPssKb` | {'int': 1652} |
| `websockifyPssKb` | {'int': 1652} |
| `windowRouterPssKb` | {'int': 1652} |
| `x11vncPssKb` | {'int': 1652} |
| `xfcePanelPssKb` | {'int': 1652} |
| `xfwm4PssKb` | {'int': 1652} |
| `xvfbPssKb` | {'int': 1652} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 327} |
| `kind` | {'str': 327} |
| `source` | {'str': 327} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1652 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
