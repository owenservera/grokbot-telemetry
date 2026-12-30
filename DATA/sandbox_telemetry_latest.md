# sandbox_telemetry_parse — 2026-12-30 21:19:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3665793 lines=5210
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2366 |
| `process_role_sample` | 2366 |
| `store_fuse_start` | 468 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2366} |
| `chromeGpuPssKb` | {'int': 2366} |
| `chromeOtherPssKb` | {'int': 2366} |
| `chromeProcesses` | {'int': 2366} |
| `chromeProfiles` | {'int': 2366} |
| `chromeRendererMaxPssKb` | {'int': 2366} |
| `chromeRendererPssKb` | {'int': 2366} |
| `chromeRenderers` | {'int': 2366} |
| `chromeTabs` | {'int': 2366} |
| `chromeTabsProbedProfiles` | {'int': 2366} |
| `chromeUtilityPssKb` | {'int': 2366} |
| `desktopPssKb` | {'int': 2366} |
| `hostPssKb` | {'int': 2366} |
| `initMode` | {'str': 2366} |
| `kind` | {'str': 2366} |
| `memAvailableKb` | {'int': 2366} |
| `memTotalKb` | {'int': 2366} |
| `memoryTuning` | {'bool': 2366} |
| `otherPssKb` | {'int': 2366} |
| `processes` | {'int': 2366} |
| `pssFallbackProcesses` | {'int': 2366} |
| `pssShmemKb` | {'int': 2366} |
| `shmemKb` | {'int': 2366} |
| `systemdProcesses` | {'int': 2366} |
| `systemdPssKb` | {'int': 2366} |
| `tmpfsDevShmKb` | {'int': 2366} |
| `tmpfsOtherKb` | {'int': 2366} |
| `tmpfsRunKb` | {'int': 2366} |
| `tmpfsRunUserKb` | {'int': 2366} |
| `tmpfsTailnetKb` | {'int': 2366} |
| `tmpfsTotalUsedKb` | {'int': 2366} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2366} |
| `boundedLogPssKb` | {'int': 2366} |
| `boxNodeOtherPssKb` | {'int': 2366} |
| `boxSystemPssKb` | {'int': 2366} |
| `cookiePersistPssKb` | {'int': 2366} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2366} |
| `desktopOtherPssKb` | {'int': 2366} |
| `egressTunnelPssKb` | {'int': 2366} |
| `execDaemonPrimaryPssKb` | {'int': 2366} |
| `execDaemonWindowProcesses` | {'int': 2366} |
| `execDaemonWindowPssKb` | {'int': 2366} |
| `exitWatchPssKb` | {'int': 2366} |
| `kind` | {'str': 2366} |
| `memoryTuning` | {'bool': 2366} |
| `memoryWatchPssKb` | {'int': 2366} |
| `picomPssKb` | {'int': 2366} |
| `playwrightServerPssKb` | {'int': 2366} |
| `playwrightWorkerPssKb` | {'int': 2366} |
| `sandHostPssKb` | {'int': 2366} |
| `sessionSyncPssKb` | {'int': 2366} |
| `storeFusePssKb` | {'int': 2366} |
| `supervisorPssKb` | {'int': 2366} |
| `systemdJournaldPssKb` | {'int': 2366} |
| `systemdOtherPssKb` | {'int': 2366} |
| `trustAnchorsPssKb` | {'int': 2366} |
| `uaGovernorPssKb` | {'int': 2366} |
| `unrecognizedNodeProcesses` | {'int': 2366} |
| `unrecognizedNodePssKb` | {'int': 2366} |
| `unrecognizedOtherPssKb` | {'int': 2366} |
| `webBotAuthPssKb` | {'int': 2366} |
| `websockifyPssKb` | {'int': 2366} |
| `windowRouterPssKb` | {'int': 2366} |
| `x11vncPssKb` | {'int': 2366} |
| `xfcePanelPssKb` | {'int': 2366} |
| `xfwm4PssKb` | {'int': 2366} |
| `xvfbPssKb` | {'int': 2366} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 468} |
| `kind` | {'str': 468} |
| `source` | {'str': 468} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2366 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
