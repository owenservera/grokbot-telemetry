# sandbox_telemetry_parse — 2026-12-29 21:31:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2097844 lines=2982
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1354 |
| `process_role_sample` | 1354 |
| `store_fuse_start` | 266 |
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
| `chromeBrowserPssKb` | {'int': 1354} |
| `chromeGpuPssKb` | {'int': 1354} |
| `chromeOtherPssKb` | {'int': 1354} |
| `chromeProcesses` | {'int': 1354} |
| `chromeProfiles` | {'int': 1354} |
| `chromeRendererMaxPssKb` | {'int': 1354} |
| `chromeRendererPssKb` | {'int': 1354} |
| `chromeRenderers` | {'int': 1354} |
| `chromeTabs` | {'int': 1354} |
| `chromeTabsProbedProfiles` | {'int': 1354} |
| `chromeUtilityPssKb` | {'int': 1354} |
| `desktopPssKb` | {'int': 1354} |
| `hostPssKb` | {'int': 1354} |
| `initMode` | {'str': 1354} |
| `kind` | {'str': 1354} |
| `memAvailableKb` | {'int': 1354} |
| `memTotalKb` | {'int': 1354} |
| `memoryTuning` | {'bool': 1354} |
| `otherPssKb` | {'int': 1354} |
| `processes` | {'int': 1354} |
| `pssFallbackProcesses` | {'int': 1354} |
| `pssShmemKb` | {'int': 1354} |
| `shmemKb` | {'int': 1354} |
| `systemdProcesses` | {'int': 1354} |
| `systemdPssKb` | {'int': 1354} |
| `tmpfsDevShmKb` | {'int': 1354} |
| `tmpfsOtherKb` | {'int': 1354} |
| `tmpfsRunKb` | {'int': 1354} |
| `tmpfsRunUserKb` | {'int': 1354} |
| `tmpfsTailnetKb` | {'int': 1354} |
| `tmpfsTotalUsedKb` | {'int': 1354} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1354} |
| `boundedLogPssKb` | {'int': 1354} |
| `boxNodeOtherPssKb` | {'int': 1354} |
| `boxSystemPssKb` | {'int': 1354} |
| `cookiePersistPssKb` | {'int': 1354} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1354} |
| `desktopOtherPssKb` | {'int': 1354} |
| `egressTunnelPssKb` | {'int': 1354} |
| `execDaemonPrimaryPssKb` | {'int': 1354} |
| `execDaemonWindowProcesses` | {'int': 1354} |
| `execDaemonWindowPssKb` | {'int': 1354} |
| `exitWatchPssKb` | {'int': 1354} |
| `kind` | {'str': 1354} |
| `memoryTuning` | {'bool': 1354} |
| `memoryWatchPssKb` | {'int': 1354} |
| `picomPssKb` | {'int': 1354} |
| `playwrightServerPssKb` | {'int': 1354} |
| `playwrightWorkerPssKb` | {'int': 1354} |
| `sandHostPssKb` | {'int': 1354} |
| `sessionSyncPssKb` | {'int': 1354} |
| `storeFusePssKb` | {'int': 1354} |
| `supervisorPssKb` | {'int': 1354} |
| `systemdJournaldPssKb` | {'int': 1354} |
| `systemdOtherPssKb` | {'int': 1354} |
| `trustAnchorsPssKb` | {'int': 1354} |
| `uaGovernorPssKb` | {'int': 1354} |
| `unrecognizedNodeProcesses` | {'int': 1354} |
| `unrecognizedNodePssKb` | {'int': 1354} |
| `unrecognizedOtherPssKb` | {'int': 1354} |
| `webBotAuthPssKb` | {'int': 1354} |
| `websockifyPssKb` | {'int': 1354} |
| `windowRouterPssKb` | {'int': 1354} |
| `x11vncPssKb` | {'int': 1354} |
| `xfcePanelPssKb` | {'int': 1354} |
| `xfwm4PssKb` | {'int': 1354} |
| `xvfbPssKb` | {'int': 1354} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 266} |
| `kind` | {'str': 266} |
| `source` | {'str': 266} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1354 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
