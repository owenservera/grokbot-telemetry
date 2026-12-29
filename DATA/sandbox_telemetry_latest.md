# sandbox_telemetry_parse — 2026-12-29 01:27:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=763032 lines=1091
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 492 |
| `process_role_sample` | 492 |
| `store_fuse_start` | 99 |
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
| `chromeBrowserPssKb` | {'int': 492} |
| `chromeGpuPssKb` | {'int': 492} |
| `chromeOtherPssKb` | {'int': 492} |
| `chromeProcesses` | {'int': 492} |
| `chromeProfiles` | {'int': 492} |
| `chromeRendererMaxPssKb` | {'int': 492} |
| `chromeRendererPssKb` | {'int': 492} |
| `chromeRenderers` | {'int': 492} |
| `chromeTabs` | {'int': 492} |
| `chromeTabsProbedProfiles` | {'int': 492} |
| `chromeUtilityPssKb` | {'int': 492} |
| `desktopPssKb` | {'int': 492} |
| `hostPssKb` | {'int': 492} |
| `initMode` | {'str': 492} |
| `kind` | {'str': 492} |
| `memAvailableKb` | {'int': 492} |
| `memTotalKb` | {'int': 492} |
| `memoryTuning` | {'bool': 492} |
| `otherPssKb` | {'int': 492} |
| `processes` | {'int': 492} |
| `pssFallbackProcesses` | {'int': 492} |
| `pssShmemKb` | {'int': 492} |
| `shmemKb` | {'int': 492} |
| `systemdProcesses` | {'int': 492} |
| `systemdPssKb` | {'int': 492} |
| `tmpfsDevShmKb` | {'int': 492} |
| `tmpfsOtherKb` | {'int': 492} |
| `tmpfsRunKb` | {'int': 492} |
| `tmpfsRunUserKb` | {'int': 492} |
| `tmpfsTailnetKb` | {'int': 492} |
| `tmpfsTotalUsedKb` | {'int': 492} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 492} |
| `boundedLogPssKb` | {'int': 492} |
| `boxNodeOtherPssKb` | {'int': 492} |
| `boxSystemPssKb` | {'int': 492} |
| `cookiePersistPssKb` | {'int': 492} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 492} |
| `desktopOtherPssKb` | {'int': 492} |
| `egressTunnelPssKb` | {'int': 492} |
| `execDaemonPrimaryPssKb` | {'int': 492} |
| `execDaemonWindowProcesses` | {'int': 492} |
| `execDaemonWindowPssKb` | {'int': 492} |
| `exitWatchPssKb` | {'int': 492} |
| `kind` | {'str': 492} |
| `memoryTuning` | {'bool': 492} |
| `memoryWatchPssKb` | {'int': 492} |
| `picomPssKb` | {'int': 492} |
| `playwrightServerPssKb` | {'int': 492} |
| `playwrightWorkerPssKb` | {'int': 492} |
| `sandHostPssKb` | {'int': 492} |
| `sessionSyncPssKb` | {'int': 492} |
| `storeFusePssKb` | {'int': 492} |
| `supervisorPssKb` | {'int': 492} |
| `systemdJournaldPssKb` | {'int': 492} |
| `systemdOtherPssKb` | {'int': 492} |
| `trustAnchorsPssKb` | {'int': 492} |
| `uaGovernorPssKb` | {'int': 492} |
| `unrecognizedNodeProcesses` | {'int': 492} |
| `unrecognizedNodePssKb` | {'int': 492} |
| `unrecognizedOtherPssKb` | {'int': 492} |
| `webBotAuthPssKb` | {'int': 492} |
| `websockifyPssKb` | {'int': 492} |
| `windowRouterPssKb` | {'int': 492} |
| `x11vncPssKb` | {'int': 492} |
| `xfcePanelPssKb` | {'int': 492} |
| `xfwm4PssKb` | {'int': 492} |
| `xvfbPssKb` | {'int': 492} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 99} |
| `kind` | {'str': 99} |
| `source` | {'str': 99} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=492 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
