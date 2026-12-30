# sandbox_telemetry_parse — 2026-12-30 01:32:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2354890 lines=3346
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1520 |
| `process_role_sample` | 1520 |
| `store_fuse_start` | 298 |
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
| `chromeBrowserPssKb` | {'int': 1520} |
| `chromeGpuPssKb` | {'int': 1520} |
| `chromeOtherPssKb` | {'int': 1520} |
| `chromeProcesses` | {'int': 1520} |
| `chromeProfiles` | {'int': 1520} |
| `chromeRendererMaxPssKb` | {'int': 1520} |
| `chromeRendererPssKb` | {'int': 1520} |
| `chromeRenderers` | {'int': 1520} |
| `chromeTabs` | {'int': 1520} |
| `chromeTabsProbedProfiles` | {'int': 1520} |
| `chromeUtilityPssKb` | {'int': 1520} |
| `desktopPssKb` | {'int': 1520} |
| `hostPssKb` | {'int': 1520} |
| `initMode` | {'str': 1520} |
| `kind` | {'str': 1520} |
| `memAvailableKb` | {'int': 1520} |
| `memTotalKb` | {'int': 1520} |
| `memoryTuning` | {'bool': 1520} |
| `otherPssKb` | {'int': 1520} |
| `processes` | {'int': 1520} |
| `pssFallbackProcesses` | {'int': 1520} |
| `pssShmemKb` | {'int': 1520} |
| `shmemKb` | {'int': 1520} |
| `systemdProcesses` | {'int': 1520} |
| `systemdPssKb` | {'int': 1520} |
| `tmpfsDevShmKb` | {'int': 1520} |
| `tmpfsOtherKb` | {'int': 1520} |
| `tmpfsRunKb` | {'int': 1520} |
| `tmpfsRunUserKb` | {'int': 1520} |
| `tmpfsTailnetKb` | {'int': 1520} |
| `tmpfsTotalUsedKb` | {'int': 1520} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1520} |
| `boundedLogPssKb` | {'int': 1520} |
| `boxNodeOtherPssKb` | {'int': 1520} |
| `boxSystemPssKb` | {'int': 1520} |
| `cookiePersistPssKb` | {'int': 1520} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1520} |
| `desktopOtherPssKb` | {'int': 1520} |
| `egressTunnelPssKb` | {'int': 1520} |
| `execDaemonPrimaryPssKb` | {'int': 1520} |
| `execDaemonWindowProcesses` | {'int': 1520} |
| `execDaemonWindowPssKb` | {'int': 1520} |
| `exitWatchPssKb` | {'int': 1520} |
| `kind` | {'str': 1520} |
| `memoryTuning` | {'bool': 1520} |
| `memoryWatchPssKb` | {'int': 1520} |
| `picomPssKb` | {'int': 1520} |
| `playwrightServerPssKb` | {'int': 1520} |
| `playwrightWorkerPssKb` | {'int': 1520} |
| `sandHostPssKb` | {'int': 1520} |
| `sessionSyncPssKb` | {'int': 1520} |
| `storeFusePssKb` | {'int': 1520} |
| `supervisorPssKb` | {'int': 1520} |
| `systemdJournaldPssKb` | {'int': 1520} |
| `systemdOtherPssKb` | {'int': 1520} |
| `trustAnchorsPssKb` | {'int': 1520} |
| `uaGovernorPssKb` | {'int': 1520} |
| `unrecognizedNodeProcesses` | {'int': 1520} |
| `unrecognizedNodePssKb` | {'int': 1520} |
| `unrecognizedOtherPssKb` | {'int': 1520} |
| `webBotAuthPssKb` | {'int': 1520} |
| `websockifyPssKb` | {'int': 1520} |
| `windowRouterPssKb` | {'int': 1520} |
| `x11vncPssKb` | {'int': 1520} |
| `xfcePanelPssKb` | {'int': 1520} |
| `xfwm4PssKb` | {'int': 1520} |
| `xvfbPssKb` | {'int': 1520} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 298} |
| `kind` | {'str': 298} |
| `source` | {'str': 298} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1520 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
