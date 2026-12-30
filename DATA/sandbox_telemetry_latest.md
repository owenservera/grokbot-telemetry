# sandbox_telemetry_parse — 2026-12-30 03:20:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2474235 lines=3516
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1597 |
| `process_role_sample` | 1597 |
| `store_fuse_start` | 314 |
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
| `chromeBrowserPssKb` | {'int': 1597} |
| `chromeGpuPssKb` | {'int': 1597} |
| `chromeOtherPssKb` | {'int': 1597} |
| `chromeProcesses` | {'int': 1597} |
| `chromeProfiles` | {'int': 1597} |
| `chromeRendererMaxPssKb` | {'int': 1597} |
| `chromeRendererPssKb` | {'int': 1597} |
| `chromeRenderers` | {'int': 1597} |
| `chromeTabs` | {'int': 1597} |
| `chromeTabsProbedProfiles` | {'int': 1597} |
| `chromeUtilityPssKb` | {'int': 1597} |
| `desktopPssKb` | {'int': 1597} |
| `hostPssKb` | {'int': 1597} |
| `initMode` | {'str': 1597} |
| `kind` | {'str': 1597} |
| `memAvailableKb` | {'int': 1597} |
| `memTotalKb` | {'int': 1597} |
| `memoryTuning` | {'bool': 1597} |
| `otherPssKb` | {'int': 1597} |
| `processes` | {'int': 1597} |
| `pssFallbackProcesses` | {'int': 1597} |
| `pssShmemKb` | {'int': 1597} |
| `shmemKb` | {'int': 1597} |
| `systemdProcesses` | {'int': 1597} |
| `systemdPssKb` | {'int': 1597} |
| `tmpfsDevShmKb` | {'int': 1597} |
| `tmpfsOtherKb` | {'int': 1597} |
| `tmpfsRunKb` | {'int': 1597} |
| `tmpfsRunUserKb` | {'int': 1597} |
| `tmpfsTailnetKb` | {'int': 1597} |
| `tmpfsTotalUsedKb` | {'int': 1597} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1597} |
| `boundedLogPssKb` | {'int': 1597} |
| `boxNodeOtherPssKb` | {'int': 1597} |
| `boxSystemPssKb` | {'int': 1597} |
| `cookiePersistPssKb` | {'int': 1597} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1597} |
| `desktopOtherPssKb` | {'int': 1597} |
| `egressTunnelPssKb` | {'int': 1597} |
| `execDaemonPrimaryPssKb` | {'int': 1597} |
| `execDaemonWindowProcesses` | {'int': 1597} |
| `execDaemonWindowPssKb` | {'int': 1597} |
| `exitWatchPssKb` | {'int': 1597} |
| `kind` | {'str': 1597} |
| `memoryTuning` | {'bool': 1597} |
| `memoryWatchPssKb` | {'int': 1597} |
| `picomPssKb` | {'int': 1597} |
| `playwrightServerPssKb` | {'int': 1597} |
| `playwrightWorkerPssKb` | {'int': 1597} |
| `sandHostPssKb` | {'int': 1597} |
| `sessionSyncPssKb` | {'int': 1597} |
| `storeFusePssKb` | {'int': 1597} |
| `supervisorPssKb` | {'int': 1597} |
| `systemdJournaldPssKb` | {'int': 1597} |
| `systemdOtherPssKb` | {'int': 1597} |
| `trustAnchorsPssKb` | {'int': 1597} |
| `uaGovernorPssKb` | {'int': 1597} |
| `unrecognizedNodeProcesses` | {'int': 1597} |
| `unrecognizedNodePssKb` | {'int': 1597} |
| `unrecognizedOtherPssKb` | {'int': 1597} |
| `webBotAuthPssKb` | {'int': 1597} |
| `websockifyPssKb` | {'int': 1597} |
| `windowRouterPssKb` | {'int': 1597} |
| `x11vncPssKb` | {'int': 1597} |
| `xfcePanelPssKb` | {'int': 1597} |
| `xfwm4PssKb` | {'int': 1597} |
| `xvfbPssKb` | {'int': 1597} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 314} |
| `kind` | {'str': 314} |
| `source` | {'str': 314} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1597 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
