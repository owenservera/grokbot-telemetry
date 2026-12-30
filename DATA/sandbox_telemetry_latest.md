# sandbox_telemetry_parse — 2026-12-30 18:14:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3461123 lines=4918
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2234 |
| `process_role_sample` | 2234 |
| `store_fuse_start` | 442 |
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
| `chromeBrowserPssKb` | {'int': 2234} |
| `chromeGpuPssKb` | {'int': 2234} |
| `chromeOtherPssKb` | {'int': 2234} |
| `chromeProcesses` | {'int': 2234} |
| `chromeProfiles` | {'int': 2234} |
| `chromeRendererMaxPssKb` | {'int': 2234} |
| `chromeRendererPssKb` | {'int': 2234} |
| `chromeRenderers` | {'int': 2234} |
| `chromeTabs` | {'int': 2234} |
| `chromeTabsProbedProfiles` | {'int': 2234} |
| `chromeUtilityPssKb` | {'int': 2234} |
| `desktopPssKb` | {'int': 2234} |
| `hostPssKb` | {'int': 2234} |
| `initMode` | {'str': 2234} |
| `kind` | {'str': 2234} |
| `memAvailableKb` | {'int': 2234} |
| `memTotalKb` | {'int': 2234} |
| `memoryTuning` | {'bool': 2234} |
| `otherPssKb` | {'int': 2234} |
| `processes` | {'int': 2234} |
| `pssFallbackProcesses` | {'int': 2234} |
| `pssShmemKb` | {'int': 2234} |
| `shmemKb` | {'int': 2234} |
| `systemdProcesses` | {'int': 2234} |
| `systemdPssKb` | {'int': 2234} |
| `tmpfsDevShmKb` | {'int': 2234} |
| `tmpfsOtherKb` | {'int': 2234} |
| `tmpfsRunKb` | {'int': 2234} |
| `tmpfsRunUserKb` | {'int': 2234} |
| `tmpfsTailnetKb` | {'int': 2234} |
| `tmpfsTotalUsedKb` | {'int': 2234} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2234} |
| `boundedLogPssKb` | {'int': 2234} |
| `boxNodeOtherPssKb` | {'int': 2234} |
| `boxSystemPssKb` | {'int': 2234} |
| `cookiePersistPssKb` | {'int': 2234} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2234} |
| `desktopOtherPssKb` | {'int': 2234} |
| `egressTunnelPssKb` | {'int': 2234} |
| `execDaemonPrimaryPssKb` | {'int': 2234} |
| `execDaemonWindowProcesses` | {'int': 2234} |
| `execDaemonWindowPssKb` | {'int': 2234} |
| `exitWatchPssKb` | {'int': 2234} |
| `kind` | {'str': 2234} |
| `memoryTuning` | {'bool': 2234} |
| `memoryWatchPssKb` | {'int': 2234} |
| `picomPssKb` | {'int': 2234} |
| `playwrightServerPssKb` | {'int': 2234} |
| `playwrightWorkerPssKb` | {'int': 2234} |
| `sandHostPssKb` | {'int': 2234} |
| `sessionSyncPssKb` | {'int': 2234} |
| `storeFusePssKb` | {'int': 2234} |
| `supervisorPssKb` | {'int': 2234} |
| `systemdJournaldPssKb` | {'int': 2234} |
| `systemdOtherPssKb` | {'int': 2234} |
| `trustAnchorsPssKb` | {'int': 2234} |
| `uaGovernorPssKb` | {'int': 2234} |
| `unrecognizedNodeProcesses` | {'int': 2234} |
| `unrecognizedNodePssKb` | {'int': 2234} |
| `unrecognizedOtherPssKb` | {'int': 2234} |
| `webBotAuthPssKb` | {'int': 2234} |
| `websockifyPssKb` | {'int': 2234} |
| `windowRouterPssKb` | {'int': 2234} |
| `x11vncPssKb` | {'int': 2234} |
| `xfcePanelPssKb` | {'int': 2234} |
| `xfwm4PssKb` | {'int': 2234} |
| `xvfbPssKb` | {'int': 2234} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 442} |
| `kind` | {'str': 442} |
| `source` | {'str': 442} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2234 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
