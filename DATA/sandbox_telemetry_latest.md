# sandbox_telemetry_parse — 2026-12-31 21:18:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5201863 lines=7420
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3356 |
| `process_role_sample` | 3356 |
| `store_fuse_start` | 696 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3356} |
| `chromeGpuPssKb` | {'int': 3356} |
| `chromeOtherPssKb` | {'int': 3356} |
| `chromeProcesses` | {'int': 3356} |
| `chromeProfiles` | {'int': 3356} |
| `chromeRendererMaxPssKb` | {'int': 3356} |
| `chromeRendererPssKb` | {'int': 3356} |
| `chromeRenderers` | {'int': 3356} |
| `chromeTabs` | {'int': 3356} |
| `chromeTabsProbedProfiles` | {'int': 3356} |
| `chromeUtilityPssKb` | {'int': 3356} |
| `desktopPssKb` | {'int': 3356} |
| `hostPssKb` | {'int': 3356} |
| `initMode` | {'str': 3356} |
| `kind` | {'str': 3356} |
| `memAvailableKb` | {'int': 3356} |
| `memTotalKb` | {'int': 3356} |
| `memoryTuning` | {'bool': 3356} |
| `otherPssKb` | {'int': 3356} |
| `processes` | {'int': 3356} |
| `pssFallbackProcesses` | {'int': 3356} |
| `pssShmemKb` | {'int': 3356} |
| `shmemKb` | {'int': 3356} |
| `systemdProcesses` | {'int': 3356} |
| `systemdPssKb` | {'int': 3356} |
| `tmpfsDevShmKb` | {'int': 3356} |
| `tmpfsOtherKb` | {'int': 3356} |
| `tmpfsRunKb` | {'int': 3356} |
| `tmpfsRunUserKb` | {'int': 3356} |
| `tmpfsTailnetKb` | {'int': 3356} |
| `tmpfsTotalUsedKb` | {'int': 3356} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3356} |
| `boundedLogPssKb` | {'int': 3356} |
| `boxNodeOtherPssKb` | {'int': 3356} |
| `boxSystemPssKb` | {'int': 3356} |
| `cookiePersistPssKb` | {'int': 3356} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3356} |
| `desktopOtherPssKb` | {'int': 3356} |
| `egressTunnelPssKb` | {'int': 3356} |
| `execDaemonPrimaryPssKb` | {'int': 3356} |
| `execDaemonWindowProcesses` | {'int': 3356} |
| `execDaemonWindowPssKb` | {'int': 3356} |
| `exitWatchPssKb` | {'int': 3356} |
| `kind` | {'str': 3356} |
| `memoryTuning` | {'bool': 3356} |
| `memoryWatchPssKb` | {'int': 3356} |
| `picomPssKb` | {'int': 3356} |
| `playwrightServerPssKb` | {'int': 3356} |
| `playwrightWorkerPssKb` | {'int': 3356} |
| `sandHostPssKb` | {'int': 3356} |
| `sessionSyncPssKb` | {'int': 3356} |
| `storeFusePssKb` | {'int': 3356} |
| `supervisorPssKb` | {'int': 3356} |
| `systemdJournaldPssKb` | {'int': 3356} |
| `systemdOtherPssKb` | {'int': 3356} |
| `trustAnchorsPssKb` | {'int': 3356} |
| `uaGovernorPssKb` | {'int': 3356} |
| `unrecognizedNodeProcesses` | {'int': 3356} |
| `unrecognizedNodePssKb` | {'int': 3356} |
| `unrecognizedOtherPssKb` | {'int': 3356} |
| `webBotAuthPssKb` | {'int': 3356} |
| `websockifyPssKb` | {'int': 3356} |
| `windowRouterPssKb` | {'int': 3356} |
| `x11vncPssKb` | {'int': 3356} |
| `xfcePanelPssKb` | {'int': 3356} |
| `xfwm4PssKb` | {'int': 3356} |
| `xvfbPssKb` | {'int': 3356} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 696} |
| `kind` | {'str': 696} |
| `source` | {'str': 696} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3356 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
