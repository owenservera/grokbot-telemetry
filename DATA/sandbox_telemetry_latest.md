# sandbox_telemetry_parse — 2026-12-31 01:56:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3968255 lines=5644
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2561 |
| `process_role_sample` | 2561 |
| `store_fuse_start` | 510 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2561} |
| `chromeGpuPssKb` | {'int': 2561} |
| `chromeOtherPssKb` | {'int': 2561} |
| `chromeProcesses` | {'int': 2561} |
| `chromeProfiles` | {'int': 2561} |
| `chromeRendererMaxPssKb` | {'int': 2561} |
| `chromeRendererPssKb` | {'int': 2561} |
| `chromeRenderers` | {'int': 2561} |
| `chromeTabs` | {'int': 2561} |
| `chromeTabsProbedProfiles` | {'int': 2561} |
| `chromeUtilityPssKb` | {'int': 2561} |
| `desktopPssKb` | {'int': 2561} |
| `hostPssKb` | {'int': 2561} |
| `initMode` | {'str': 2561} |
| `kind` | {'str': 2561} |
| `memAvailableKb` | {'int': 2561} |
| `memTotalKb` | {'int': 2561} |
| `memoryTuning` | {'bool': 2561} |
| `otherPssKb` | {'int': 2561} |
| `processes` | {'int': 2561} |
| `pssFallbackProcesses` | {'int': 2561} |
| `pssShmemKb` | {'int': 2561} |
| `shmemKb` | {'int': 2561} |
| `systemdProcesses` | {'int': 2561} |
| `systemdPssKb` | {'int': 2561} |
| `tmpfsDevShmKb` | {'int': 2561} |
| `tmpfsOtherKb` | {'int': 2561} |
| `tmpfsRunKb` | {'int': 2561} |
| `tmpfsRunUserKb` | {'int': 2561} |
| `tmpfsTailnetKb` | {'int': 2561} |
| `tmpfsTotalUsedKb` | {'int': 2561} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2561} |
| `boundedLogPssKb` | {'int': 2561} |
| `boxNodeOtherPssKb` | {'int': 2561} |
| `boxSystemPssKb` | {'int': 2561} |
| `cookiePersistPssKb` | {'int': 2561} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2561} |
| `desktopOtherPssKb` | {'int': 2561} |
| `egressTunnelPssKb` | {'int': 2561} |
| `execDaemonPrimaryPssKb` | {'int': 2561} |
| `execDaemonWindowProcesses` | {'int': 2561} |
| `execDaemonWindowPssKb` | {'int': 2561} |
| `exitWatchPssKb` | {'int': 2561} |
| `kind` | {'str': 2561} |
| `memoryTuning` | {'bool': 2561} |
| `memoryWatchPssKb` | {'int': 2561} |
| `picomPssKb` | {'int': 2561} |
| `playwrightServerPssKb` | {'int': 2561} |
| `playwrightWorkerPssKb` | {'int': 2561} |
| `sandHostPssKb` | {'int': 2561} |
| `sessionSyncPssKb` | {'int': 2561} |
| `storeFusePssKb` | {'int': 2561} |
| `supervisorPssKb` | {'int': 2561} |
| `systemdJournaldPssKb` | {'int': 2561} |
| `systemdOtherPssKb` | {'int': 2561} |
| `trustAnchorsPssKb` | {'int': 2561} |
| `uaGovernorPssKb` | {'int': 2561} |
| `unrecognizedNodeProcesses` | {'int': 2561} |
| `unrecognizedNodePssKb` | {'int': 2561} |
| `unrecognizedOtherPssKb` | {'int': 2561} |
| `webBotAuthPssKb` | {'int': 2561} |
| `websockifyPssKb` | {'int': 2561} |
| `windowRouterPssKb` | {'int': 2561} |
| `x11vncPssKb` | {'int': 2561} |
| `xfcePanelPssKb` | {'int': 2561} |
| `xfwm4PssKb` | {'int': 2561} |
| `xvfbPssKb` | {'int': 2561} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 510} |
| `kind` | {'str': 510} |
| `source` | {'str': 510} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2561 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
