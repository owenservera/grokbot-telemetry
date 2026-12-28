# sandbox_telemetry_parse — 2026-12-28 22:07:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=518427 lines=748
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 334 |
| `process_role_sample` | 334 |
| `store_fuse_start` | 72 |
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
| `chromeBrowserPssKb` | {'int': 334} |
| `chromeGpuPssKb` | {'int': 334} |
| `chromeOtherPssKb` | {'int': 334} |
| `chromeProcesses` | {'int': 334} |
| `chromeProfiles` | {'int': 334} |
| `chromeRendererMaxPssKb` | {'int': 334} |
| `chromeRendererPssKb` | {'int': 334} |
| `chromeRenderers` | {'int': 334} |
| `chromeTabs` | {'int': 334} |
| `chromeTabsProbedProfiles` | {'int': 334} |
| `chromeUtilityPssKb` | {'int': 334} |
| `desktopPssKb` | {'int': 334} |
| `hostPssKb` | {'int': 334} |
| `initMode` | {'str': 334} |
| `kind` | {'str': 334} |
| `memAvailableKb` | {'int': 334} |
| `memTotalKb` | {'int': 334} |
| `memoryTuning` | {'bool': 334} |
| `otherPssKb` | {'int': 334} |
| `processes` | {'int': 334} |
| `pssFallbackProcesses` | {'int': 334} |
| `pssShmemKb` | {'int': 334} |
| `shmemKb` | {'int': 334} |
| `systemdProcesses` | {'int': 334} |
| `systemdPssKb` | {'int': 334} |
| `tmpfsDevShmKb` | {'int': 334} |
| `tmpfsOtherKb` | {'int': 334} |
| `tmpfsRunKb` | {'int': 334} |
| `tmpfsRunUserKb` | {'int': 334} |
| `tmpfsTailnetKb` | {'int': 334} |
| `tmpfsTotalUsedKb` | {'int': 334} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 334} |
| `boundedLogPssKb` | {'int': 334} |
| `boxNodeOtherPssKb` | {'int': 334} |
| `boxSystemPssKb` | {'int': 334} |
| `cookiePersistPssKb` | {'int': 334} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 334} |
| `desktopOtherPssKb` | {'int': 334} |
| `egressTunnelPssKb` | {'int': 334} |
| `execDaemonPrimaryPssKb` | {'int': 334} |
| `execDaemonWindowProcesses` | {'int': 334} |
| `execDaemonWindowPssKb` | {'int': 334} |
| `exitWatchPssKb` | {'int': 334} |
| `kind` | {'str': 334} |
| `memoryTuning` | {'bool': 334} |
| `memoryWatchPssKb` | {'int': 334} |
| `picomPssKb` | {'int': 334} |
| `playwrightServerPssKb` | {'int': 334} |
| `playwrightWorkerPssKb` | {'int': 334} |
| `sandHostPssKb` | {'int': 334} |
| `sessionSyncPssKb` | {'int': 334} |
| `storeFusePssKb` | {'int': 334} |
| `supervisorPssKb` | {'int': 334} |
| `systemdJournaldPssKb` | {'int': 334} |
| `systemdOtherPssKb` | {'int': 334} |
| `trustAnchorsPssKb` | {'int': 334} |
| `uaGovernorPssKb` | {'int': 334} |
| `unrecognizedNodeProcesses` | {'int': 334} |
| `unrecognizedNodePssKb` | {'int': 334} |
| `unrecognizedOtherPssKb` | {'int': 334} |
| `webBotAuthPssKb` | {'int': 334} |
| `websockifyPssKb` | {'int': 334} |
| `windowRouterPssKb` | {'int': 334} |
| `x11vncPssKb` | {'int': 334} |
| `xfcePanelPssKb` | {'int': 334} |
| `xfwm4PssKb` | {'int': 334} |
| `xvfbPssKb` | {'int': 334} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 72} |
| `kind` | {'str': 72} |
| `source` | {'str': 72} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=334 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
