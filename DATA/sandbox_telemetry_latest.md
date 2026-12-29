# sandbox_telemetry_parse — 2026-12-29 03:09:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=868676 lines=1244
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 560 |
| `process_role_sample` | 560 |
| `store_fuse_start` | 116 |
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
| `chromeBrowserPssKb` | {'int': 560} |
| `chromeGpuPssKb` | {'int': 560} |
| `chromeOtherPssKb` | {'int': 560} |
| `chromeProcesses` | {'int': 560} |
| `chromeProfiles` | {'int': 560} |
| `chromeRendererMaxPssKb` | {'int': 560} |
| `chromeRendererPssKb` | {'int': 560} |
| `chromeRenderers` | {'int': 560} |
| `chromeTabs` | {'int': 560} |
| `chromeTabsProbedProfiles` | {'int': 560} |
| `chromeUtilityPssKb` | {'int': 560} |
| `desktopPssKb` | {'int': 560} |
| `hostPssKb` | {'int': 560} |
| `initMode` | {'str': 560} |
| `kind` | {'str': 560} |
| `memAvailableKb` | {'int': 560} |
| `memTotalKb` | {'int': 560} |
| `memoryTuning` | {'bool': 560} |
| `otherPssKb` | {'int': 560} |
| `processes` | {'int': 560} |
| `pssFallbackProcesses` | {'int': 560} |
| `pssShmemKb` | {'int': 560} |
| `shmemKb` | {'int': 560} |
| `systemdProcesses` | {'int': 560} |
| `systemdPssKb` | {'int': 560} |
| `tmpfsDevShmKb` | {'int': 560} |
| `tmpfsOtherKb` | {'int': 560} |
| `tmpfsRunKb` | {'int': 560} |
| `tmpfsRunUserKb` | {'int': 560} |
| `tmpfsTailnetKb` | {'int': 560} |
| `tmpfsTotalUsedKb` | {'int': 560} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 560} |
| `boundedLogPssKb` | {'int': 560} |
| `boxNodeOtherPssKb` | {'int': 560} |
| `boxSystemPssKb` | {'int': 560} |
| `cookiePersistPssKb` | {'int': 560} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 560} |
| `desktopOtherPssKb` | {'int': 560} |
| `egressTunnelPssKb` | {'int': 560} |
| `execDaemonPrimaryPssKb` | {'int': 560} |
| `execDaemonWindowProcesses` | {'int': 560} |
| `execDaemonWindowPssKb` | {'int': 560} |
| `exitWatchPssKb` | {'int': 560} |
| `kind` | {'str': 560} |
| `memoryTuning` | {'bool': 560} |
| `memoryWatchPssKb` | {'int': 560} |
| `picomPssKb` | {'int': 560} |
| `playwrightServerPssKb` | {'int': 560} |
| `playwrightWorkerPssKb` | {'int': 560} |
| `sandHostPssKb` | {'int': 560} |
| `sessionSyncPssKb` | {'int': 560} |
| `storeFusePssKb` | {'int': 560} |
| `supervisorPssKb` | {'int': 560} |
| `systemdJournaldPssKb` | {'int': 560} |
| `systemdOtherPssKb` | {'int': 560} |
| `trustAnchorsPssKb` | {'int': 560} |
| `uaGovernorPssKb` | {'int': 560} |
| `unrecognizedNodeProcesses` | {'int': 560} |
| `unrecognizedNodePssKb` | {'int': 560} |
| `unrecognizedOtherPssKb` | {'int': 560} |
| `webBotAuthPssKb` | {'int': 560} |
| `websockifyPssKb` | {'int': 560} |
| `windowRouterPssKb` | {'int': 560} |
| `x11vncPssKb` | {'int': 560} |
| `xfcePanelPssKb` | {'int': 560} |
| `xfwm4PssKb` | {'int': 560} |
| `xvfbPssKb` | {'int': 560} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 116} |
| `kind` | {'str': 116} |
| `source` | {'str': 116} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=560 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
