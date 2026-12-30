# sandbox_telemetry_parse — 2026-12-30 10:09:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2944580 lines=4177
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1901 |
| `process_role_sample` | 1901 |
| `store_fuse_start` | 367 |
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
| `chromeBrowserPssKb` | {'int': 1901} |
| `chromeGpuPssKb` | {'int': 1901} |
| `chromeOtherPssKb` | {'int': 1901} |
| `chromeProcesses` | {'int': 1901} |
| `chromeProfiles` | {'int': 1901} |
| `chromeRendererMaxPssKb` | {'int': 1901} |
| `chromeRendererPssKb` | {'int': 1901} |
| `chromeRenderers` | {'int': 1901} |
| `chromeTabs` | {'int': 1901} |
| `chromeTabsProbedProfiles` | {'int': 1901} |
| `chromeUtilityPssKb` | {'int': 1901} |
| `desktopPssKb` | {'int': 1901} |
| `hostPssKb` | {'int': 1901} |
| `initMode` | {'str': 1901} |
| `kind` | {'str': 1901} |
| `memAvailableKb` | {'int': 1901} |
| `memTotalKb` | {'int': 1901} |
| `memoryTuning` | {'bool': 1901} |
| `otherPssKb` | {'int': 1901} |
| `processes` | {'int': 1901} |
| `pssFallbackProcesses` | {'int': 1901} |
| `pssShmemKb` | {'int': 1901} |
| `shmemKb` | {'int': 1901} |
| `systemdProcesses` | {'int': 1901} |
| `systemdPssKb` | {'int': 1901} |
| `tmpfsDevShmKb` | {'int': 1901} |
| `tmpfsOtherKb` | {'int': 1901} |
| `tmpfsRunKb` | {'int': 1901} |
| `tmpfsRunUserKb` | {'int': 1901} |
| `tmpfsTailnetKb` | {'int': 1901} |
| `tmpfsTotalUsedKb` | {'int': 1901} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1901} |
| `boundedLogPssKb` | {'int': 1901} |
| `boxNodeOtherPssKb` | {'int': 1901} |
| `boxSystemPssKb` | {'int': 1901} |
| `cookiePersistPssKb` | {'int': 1901} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1901} |
| `desktopOtherPssKb` | {'int': 1901} |
| `egressTunnelPssKb` | {'int': 1901} |
| `execDaemonPrimaryPssKb` | {'int': 1901} |
| `execDaemonWindowProcesses` | {'int': 1901} |
| `execDaemonWindowPssKb` | {'int': 1901} |
| `exitWatchPssKb` | {'int': 1901} |
| `kind` | {'str': 1901} |
| `memoryTuning` | {'bool': 1901} |
| `memoryWatchPssKb` | {'int': 1901} |
| `picomPssKb` | {'int': 1901} |
| `playwrightServerPssKb` | {'int': 1901} |
| `playwrightWorkerPssKb` | {'int': 1901} |
| `sandHostPssKb` | {'int': 1901} |
| `sessionSyncPssKb` | {'int': 1901} |
| `storeFusePssKb` | {'int': 1901} |
| `supervisorPssKb` | {'int': 1901} |
| `systemdJournaldPssKb` | {'int': 1901} |
| `systemdOtherPssKb` | {'int': 1901} |
| `trustAnchorsPssKb` | {'int': 1901} |
| `uaGovernorPssKb` | {'int': 1901} |
| `unrecognizedNodeProcesses` | {'int': 1901} |
| `unrecognizedNodePssKb` | {'int': 1901} |
| `unrecognizedOtherPssKb` | {'int': 1901} |
| `webBotAuthPssKb` | {'int': 1901} |
| `websockifyPssKb` | {'int': 1901} |
| `windowRouterPssKb` | {'int': 1901} |
| `x11vncPssKb` | {'int': 1901} |
| `xfcePanelPssKb` | {'int': 1901} |
| `xfwm4PssKb` | {'int': 1901} |
| `xvfbPssKb` | {'int': 1901} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 367} |
| `kind` | {'str': 367} |
| `source` | {'str': 367} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1901 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
