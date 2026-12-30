# sandbox_telemetry_parse — 2026-12-30 17:54:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3444037 lines=4893
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2223 |
| `process_role_sample` | 2223 |
| `store_fuse_start` | 439 |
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
| `chromeBrowserPssKb` | {'int': 2223} |
| `chromeGpuPssKb` | {'int': 2223} |
| `chromeOtherPssKb` | {'int': 2223} |
| `chromeProcesses` | {'int': 2223} |
| `chromeProfiles` | {'int': 2223} |
| `chromeRendererMaxPssKb` | {'int': 2223} |
| `chromeRendererPssKb` | {'int': 2223} |
| `chromeRenderers` | {'int': 2223} |
| `chromeTabs` | {'int': 2223} |
| `chromeTabsProbedProfiles` | {'int': 2223} |
| `chromeUtilityPssKb` | {'int': 2223} |
| `desktopPssKb` | {'int': 2223} |
| `hostPssKb` | {'int': 2223} |
| `initMode` | {'str': 2223} |
| `kind` | {'str': 2223} |
| `memAvailableKb` | {'int': 2223} |
| `memTotalKb` | {'int': 2223} |
| `memoryTuning` | {'bool': 2223} |
| `otherPssKb` | {'int': 2223} |
| `processes` | {'int': 2223} |
| `pssFallbackProcesses` | {'int': 2223} |
| `pssShmemKb` | {'int': 2223} |
| `shmemKb` | {'int': 2223} |
| `systemdProcesses` | {'int': 2223} |
| `systemdPssKb` | {'int': 2223} |
| `tmpfsDevShmKb` | {'int': 2223} |
| `tmpfsOtherKb` | {'int': 2223} |
| `tmpfsRunKb` | {'int': 2223} |
| `tmpfsRunUserKb` | {'int': 2223} |
| `tmpfsTailnetKb` | {'int': 2223} |
| `tmpfsTotalUsedKb` | {'int': 2223} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2223} |
| `boundedLogPssKb` | {'int': 2223} |
| `boxNodeOtherPssKb` | {'int': 2223} |
| `boxSystemPssKb` | {'int': 2223} |
| `cookiePersistPssKb` | {'int': 2223} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2223} |
| `desktopOtherPssKb` | {'int': 2223} |
| `egressTunnelPssKb` | {'int': 2223} |
| `execDaemonPrimaryPssKb` | {'int': 2223} |
| `execDaemonWindowProcesses` | {'int': 2223} |
| `execDaemonWindowPssKb` | {'int': 2223} |
| `exitWatchPssKb` | {'int': 2223} |
| `kind` | {'str': 2223} |
| `memoryTuning` | {'bool': 2223} |
| `memoryWatchPssKb` | {'int': 2223} |
| `picomPssKb` | {'int': 2223} |
| `playwrightServerPssKb` | {'int': 2223} |
| `playwrightWorkerPssKb` | {'int': 2223} |
| `sandHostPssKb` | {'int': 2223} |
| `sessionSyncPssKb` | {'int': 2223} |
| `storeFusePssKb` | {'int': 2223} |
| `supervisorPssKb` | {'int': 2223} |
| `systemdJournaldPssKb` | {'int': 2223} |
| `systemdOtherPssKb` | {'int': 2223} |
| `trustAnchorsPssKb` | {'int': 2223} |
| `uaGovernorPssKb` | {'int': 2223} |
| `unrecognizedNodeProcesses` | {'int': 2223} |
| `unrecognizedNodePssKb` | {'int': 2223} |
| `unrecognizedOtherPssKb` | {'int': 2223} |
| `webBotAuthPssKb` | {'int': 2223} |
| `websockifyPssKb` | {'int': 2223} |
| `windowRouterPssKb` | {'int': 2223} |
| `x11vncPssKb` | {'int': 2223} |
| `xfcePanelPssKb` | {'int': 2223} |
| `xfwm4PssKb` | {'int': 2223} |
| `xvfbPssKb` | {'int': 2223} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 439} |
| `kind` | {'str': 439} |
| `source` | {'str': 439} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2223 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
