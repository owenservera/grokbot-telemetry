# sandbox_telemetry_parse — 2026-12-30 09:26:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2893589 lines=4106
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1868 |
| `process_role_sample` | 1868 |
| `store_fuse_start` | 362 |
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
| `chromeBrowserPssKb` | {'int': 1868} |
| `chromeGpuPssKb` | {'int': 1868} |
| `chromeOtherPssKb` | {'int': 1868} |
| `chromeProcesses` | {'int': 1868} |
| `chromeProfiles` | {'int': 1868} |
| `chromeRendererMaxPssKb` | {'int': 1868} |
| `chromeRendererPssKb` | {'int': 1868} |
| `chromeRenderers` | {'int': 1868} |
| `chromeTabs` | {'int': 1868} |
| `chromeTabsProbedProfiles` | {'int': 1868} |
| `chromeUtilityPssKb` | {'int': 1868} |
| `desktopPssKb` | {'int': 1868} |
| `hostPssKb` | {'int': 1868} |
| `initMode` | {'str': 1868} |
| `kind` | {'str': 1868} |
| `memAvailableKb` | {'int': 1868} |
| `memTotalKb` | {'int': 1868} |
| `memoryTuning` | {'bool': 1868} |
| `otherPssKb` | {'int': 1868} |
| `processes` | {'int': 1868} |
| `pssFallbackProcesses` | {'int': 1868} |
| `pssShmemKb` | {'int': 1868} |
| `shmemKb` | {'int': 1868} |
| `systemdProcesses` | {'int': 1868} |
| `systemdPssKb` | {'int': 1868} |
| `tmpfsDevShmKb` | {'int': 1868} |
| `tmpfsOtherKb` | {'int': 1868} |
| `tmpfsRunKb` | {'int': 1868} |
| `tmpfsRunUserKb` | {'int': 1868} |
| `tmpfsTailnetKb` | {'int': 1868} |
| `tmpfsTotalUsedKb` | {'int': 1868} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1868} |
| `boundedLogPssKb` | {'int': 1868} |
| `boxNodeOtherPssKb` | {'int': 1868} |
| `boxSystemPssKb` | {'int': 1868} |
| `cookiePersistPssKb` | {'int': 1868} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1868} |
| `desktopOtherPssKb` | {'int': 1868} |
| `egressTunnelPssKb` | {'int': 1868} |
| `execDaemonPrimaryPssKb` | {'int': 1868} |
| `execDaemonWindowProcesses` | {'int': 1868} |
| `execDaemonWindowPssKb` | {'int': 1868} |
| `exitWatchPssKb` | {'int': 1868} |
| `kind` | {'str': 1868} |
| `memoryTuning` | {'bool': 1868} |
| `memoryWatchPssKb` | {'int': 1868} |
| `picomPssKb` | {'int': 1868} |
| `playwrightServerPssKb` | {'int': 1868} |
| `playwrightWorkerPssKb` | {'int': 1868} |
| `sandHostPssKb` | {'int': 1868} |
| `sessionSyncPssKb` | {'int': 1868} |
| `storeFusePssKb` | {'int': 1868} |
| `supervisorPssKb` | {'int': 1868} |
| `systemdJournaldPssKb` | {'int': 1868} |
| `systemdOtherPssKb` | {'int': 1868} |
| `trustAnchorsPssKb` | {'int': 1868} |
| `uaGovernorPssKb` | {'int': 1868} |
| `unrecognizedNodeProcesses` | {'int': 1868} |
| `unrecognizedNodePssKb` | {'int': 1868} |
| `unrecognizedOtherPssKb` | {'int': 1868} |
| `webBotAuthPssKb` | {'int': 1868} |
| `websockifyPssKb` | {'int': 1868} |
| `windowRouterPssKb` | {'int': 1868} |
| `x11vncPssKb` | {'int': 1868} |
| `xfcePanelPssKb` | {'int': 1868} |
| `xfwm4PssKb` | {'int': 1868} |
| `xvfbPssKb` | {'int': 1868} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 362} |
| `kind` | {'str': 362} |
| `source` | {'str': 362} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1868 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
