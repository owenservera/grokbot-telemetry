# sandbox_telemetry_parse — 2026-12-30 09:39:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2907547 lines=4126
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1877 |
| `process_role_sample` | 1877 |
| `store_fuse_start` | 364 |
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
| `chromeBrowserPssKb` | {'int': 1877} |
| `chromeGpuPssKb` | {'int': 1877} |
| `chromeOtherPssKb` | {'int': 1877} |
| `chromeProcesses` | {'int': 1877} |
| `chromeProfiles` | {'int': 1877} |
| `chromeRendererMaxPssKb` | {'int': 1877} |
| `chromeRendererPssKb` | {'int': 1877} |
| `chromeRenderers` | {'int': 1877} |
| `chromeTabs` | {'int': 1877} |
| `chromeTabsProbedProfiles` | {'int': 1877} |
| `chromeUtilityPssKb` | {'int': 1877} |
| `desktopPssKb` | {'int': 1877} |
| `hostPssKb` | {'int': 1877} |
| `initMode` | {'str': 1877} |
| `kind` | {'str': 1877} |
| `memAvailableKb` | {'int': 1877} |
| `memTotalKb` | {'int': 1877} |
| `memoryTuning` | {'bool': 1877} |
| `otherPssKb` | {'int': 1877} |
| `processes` | {'int': 1877} |
| `pssFallbackProcesses` | {'int': 1877} |
| `pssShmemKb` | {'int': 1877} |
| `shmemKb` | {'int': 1877} |
| `systemdProcesses` | {'int': 1877} |
| `systemdPssKb` | {'int': 1877} |
| `tmpfsDevShmKb` | {'int': 1877} |
| `tmpfsOtherKb` | {'int': 1877} |
| `tmpfsRunKb` | {'int': 1877} |
| `tmpfsRunUserKb` | {'int': 1877} |
| `tmpfsTailnetKb` | {'int': 1877} |
| `tmpfsTotalUsedKb` | {'int': 1877} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1877} |
| `boundedLogPssKb` | {'int': 1877} |
| `boxNodeOtherPssKb` | {'int': 1877} |
| `boxSystemPssKb` | {'int': 1877} |
| `cookiePersistPssKb` | {'int': 1877} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1877} |
| `desktopOtherPssKb` | {'int': 1877} |
| `egressTunnelPssKb` | {'int': 1877} |
| `execDaemonPrimaryPssKb` | {'int': 1877} |
| `execDaemonWindowProcesses` | {'int': 1877} |
| `execDaemonWindowPssKb` | {'int': 1877} |
| `exitWatchPssKb` | {'int': 1877} |
| `kind` | {'str': 1877} |
| `memoryTuning` | {'bool': 1877} |
| `memoryWatchPssKb` | {'int': 1877} |
| `picomPssKb` | {'int': 1877} |
| `playwrightServerPssKb` | {'int': 1877} |
| `playwrightWorkerPssKb` | {'int': 1877} |
| `sandHostPssKb` | {'int': 1877} |
| `sessionSyncPssKb` | {'int': 1877} |
| `storeFusePssKb` | {'int': 1877} |
| `supervisorPssKb` | {'int': 1877} |
| `systemdJournaldPssKb` | {'int': 1877} |
| `systemdOtherPssKb` | {'int': 1877} |
| `trustAnchorsPssKb` | {'int': 1877} |
| `uaGovernorPssKb` | {'int': 1877} |
| `unrecognizedNodeProcesses` | {'int': 1877} |
| `unrecognizedNodePssKb` | {'int': 1877} |
| `unrecognizedOtherPssKb` | {'int': 1877} |
| `webBotAuthPssKb` | {'int': 1877} |
| `websockifyPssKb` | {'int': 1877} |
| `windowRouterPssKb` | {'int': 1877} |
| `x11vncPssKb` | {'int': 1877} |
| `xfcePanelPssKb` | {'int': 1877} |
| `xfwm4PssKb` | {'int': 1877} |
| `xvfbPssKb` | {'int': 1877} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 364} |
| `kind` | {'str': 364} |
| `source` | {'str': 364} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1877 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
