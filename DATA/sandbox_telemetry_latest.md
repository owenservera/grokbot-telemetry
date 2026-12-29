# sandbox_telemetry_parse — 2026-12-29 14:48:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1630737 lines=2328
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1052 |
| `process_role_sample` | 1052 |
| `store_fuse_start` | 216 |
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
| `chromeBrowserPssKb` | {'int': 1052} |
| `chromeGpuPssKb` | {'int': 1052} |
| `chromeOtherPssKb` | {'int': 1052} |
| `chromeProcesses` | {'int': 1052} |
| `chromeProfiles` | {'int': 1052} |
| `chromeRendererMaxPssKb` | {'int': 1052} |
| `chromeRendererPssKb` | {'int': 1052} |
| `chromeRenderers` | {'int': 1052} |
| `chromeTabs` | {'int': 1052} |
| `chromeTabsProbedProfiles` | {'int': 1052} |
| `chromeUtilityPssKb` | {'int': 1052} |
| `desktopPssKb` | {'int': 1052} |
| `hostPssKb` | {'int': 1052} |
| `initMode` | {'str': 1052} |
| `kind` | {'str': 1052} |
| `memAvailableKb` | {'int': 1052} |
| `memTotalKb` | {'int': 1052} |
| `memoryTuning` | {'bool': 1052} |
| `otherPssKb` | {'int': 1052} |
| `processes` | {'int': 1052} |
| `pssFallbackProcesses` | {'int': 1052} |
| `pssShmemKb` | {'int': 1052} |
| `shmemKb` | {'int': 1052} |
| `systemdProcesses` | {'int': 1052} |
| `systemdPssKb` | {'int': 1052} |
| `tmpfsDevShmKb` | {'int': 1052} |
| `tmpfsOtherKb` | {'int': 1052} |
| `tmpfsRunKb` | {'int': 1052} |
| `tmpfsRunUserKb` | {'int': 1052} |
| `tmpfsTailnetKb` | {'int': 1052} |
| `tmpfsTotalUsedKb` | {'int': 1052} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1052} |
| `boundedLogPssKb` | {'int': 1052} |
| `boxNodeOtherPssKb` | {'int': 1052} |
| `boxSystemPssKb` | {'int': 1052} |
| `cookiePersistPssKb` | {'int': 1052} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1052} |
| `desktopOtherPssKb` | {'int': 1052} |
| `egressTunnelPssKb` | {'int': 1052} |
| `execDaemonPrimaryPssKb` | {'int': 1052} |
| `execDaemonWindowProcesses` | {'int': 1052} |
| `execDaemonWindowPssKb` | {'int': 1052} |
| `exitWatchPssKb` | {'int': 1052} |
| `kind` | {'str': 1052} |
| `memoryTuning` | {'bool': 1052} |
| `memoryWatchPssKb` | {'int': 1052} |
| `picomPssKb` | {'int': 1052} |
| `playwrightServerPssKb` | {'int': 1052} |
| `playwrightWorkerPssKb` | {'int': 1052} |
| `sandHostPssKb` | {'int': 1052} |
| `sessionSyncPssKb` | {'int': 1052} |
| `storeFusePssKb` | {'int': 1052} |
| `supervisorPssKb` | {'int': 1052} |
| `systemdJournaldPssKb` | {'int': 1052} |
| `systemdOtherPssKb` | {'int': 1052} |
| `trustAnchorsPssKb` | {'int': 1052} |
| `uaGovernorPssKb` | {'int': 1052} |
| `unrecognizedNodeProcesses` | {'int': 1052} |
| `unrecognizedNodePssKb` | {'int': 1052} |
| `unrecognizedOtherPssKb` | {'int': 1052} |
| `webBotAuthPssKb` | {'int': 1052} |
| `websockifyPssKb` | {'int': 1052} |
| `windowRouterPssKb` | {'int': 1052} |
| `x11vncPssKb` | {'int': 1052} |
| `xfcePanelPssKb` | {'int': 1052} |
| `xfwm4PssKb` | {'int': 1052} |
| `xvfbPssKb` | {'int': 1052} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 216} |
| `kind` | {'str': 216} |
| `source` | {'str': 216} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1052 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
