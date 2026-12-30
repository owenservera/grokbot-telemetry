# sandbox_telemetry_parse — 2026-12-30 02:54:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2441706 lines=3470
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1576 |
| `process_role_sample` | 1576 |
| `store_fuse_start` | 310 |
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
| `chromeBrowserPssKb` | {'int': 1576} |
| `chromeGpuPssKb` | {'int': 1576} |
| `chromeOtherPssKb` | {'int': 1576} |
| `chromeProcesses` | {'int': 1576} |
| `chromeProfiles` | {'int': 1576} |
| `chromeRendererMaxPssKb` | {'int': 1576} |
| `chromeRendererPssKb` | {'int': 1576} |
| `chromeRenderers` | {'int': 1576} |
| `chromeTabs` | {'int': 1576} |
| `chromeTabsProbedProfiles` | {'int': 1576} |
| `chromeUtilityPssKb` | {'int': 1576} |
| `desktopPssKb` | {'int': 1576} |
| `hostPssKb` | {'int': 1576} |
| `initMode` | {'str': 1576} |
| `kind` | {'str': 1576} |
| `memAvailableKb` | {'int': 1576} |
| `memTotalKb` | {'int': 1576} |
| `memoryTuning` | {'bool': 1576} |
| `otherPssKb` | {'int': 1576} |
| `processes` | {'int': 1576} |
| `pssFallbackProcesses` | {'int': 1576} |
| `pssShmemKb` | {'int': 1576} |
| `shmemKb` | {'int': 1576} |
| `systemdProcesses` | {'int': 1576} |
| `systemdPssKb` | {'int': 1576} |
| `tmpfsDevShmKb` | {'int': 1576} |
| `tmpfsOtherKb` | {'int': 1576} |
| `tmpfsRunKb` | {'int': 1576} |
| `tmpfsRunUserKb` | {'int': 1576} |
| `tmpfsTailnetKb` | {'int': 1576} |
| `tmpfsTotalUsedKb` | {'int': 1576} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1576} |
| `boundedLogPssKb` | {'int': 1576} |
| `boxNodeOtherPssKb` | {'int': 1576} |
| `boxSystemPssKb` | {'int': 1576} |
| `cookiePersistPssKb` | {'int': 1576} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1576} |
| `desktopOtherPssKb` | {'int': 1576} |
| `egressTunnelPssKb` | {'int': 1576} |
| `execDaemonPrimaryPssKb` | {'int': 1576} |
| `execDaemonWindowProcesses` | {'int': 1576} |
| `execDaemonWindowPssKb` | {'int': 1576} |
| `exitWatchPssKb` | {'int': 1576} |
| `kind` | {'str': 1576} |
| `memoryTuning` | {'bool': 1576} |
| `memoryWatchPssKb` | {'int': 1576} |
| `picomPssKb` | {'int': 1576} |
| `playwrightServerPssKb` | {'int': 1576} |
| `playwrightWorkerPssKb` | {'int': 1576} |
| `sandHostPssKb` | {'int': 1576} |
| `sessionSyncPssKb` | {'int': 1576} |
| `storeFusePssKb` | {'int': 1576} |
| `supervisorPssKb` | {'int': 1576} |
| `systemdJournaldPssKb` | {'int': 1576} |
| `systemdOtherPssKb` | {'int': 1576} |
| `trustAnchorsPssKb` | {'int': 1576} |
| `uaGovernorPssKb` | {'int': 1576} |
| `unrecognizedNodeProcesses` | {'int': 1576} |
| `unrecognizedNodePssKb` | {'int': 1576} |
| `unrecognizedOtherPssKb` | {'int': 1576} |
| `webBotAuthPssKb` | {'int': 1576} |
| `websockifyPssKb` | {'int': 1576} |
| `windowRouterPssKb` | {'int': 1576} |
| `x11vncPssKb` | {'int': 1576} |
| `xfcePanelPssKb` | {'int': 1576} |
| `xfwm4PssKb` | {'int': 1576} |
| `xvfbPssKb` | {'int': 1576} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 310} |
| `kind` | {'str': 310} |
| `source` | {'str': 310} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1576 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
