# sandbox_telemetry_parse — 2026-12-31 09:58:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4478506 lines=6375
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2890 |
| `process_role_sample` | 2890 |
| `store_fuse_start` | 583 |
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
| `chromeBrowserPssKb` | {'int': 2890} |
| `chromeGpuPssKb` | {'int': 2890} |
| `chromeOtherPssKb` | {'int': 2890} |
| `chromeProcesses` | {'int': 2890} |
| `chromeProfiles` | {'int': 2890} |
| `chromeRendererMaxPssKb` | {'int': 2890} |
| `chromeRendererPssKb` | {'int': 2890} |
| `chromeRenderers` | {'int': 2890} |
| `chromeTabs` | {'int': 2890} |
| `chromeTabsProbedProfiles` | {'int': 2890} |
| `chromeUtilityPssKb` | {'int': 2890} |
| `desktopPssKb` | {'int': 2890} |
| `hostPssKb` | {'int': 2890} |
| `initMode` | {'str': 2890} |
| `kind` | {'str': 2890} |
| `memAvailableKb` | {'int': 2890} |
| `memTotalKb` | {'int': 2890} |
| `memoryTuning` | {'bool': 2890} |
| `otherPssKb` | {'int': 2890} |
| `processes` | {'int': 2890} |
| `pssFallbackProcesses` | {'int': 2890} |
| `pssShmemKb` | {'int': 2890} |
| `shmemKb` | {'int': 2890} |
| `systemdProcesses` | {'int': 2890} |
| `systemdPssKb` | {'int': 2890} |
| `tmpfsDevShmKb` | {'int': 2890} |
| `tmpfsOtherKb` | {'int': 2890} |
| `tmpfsRunKb` | {'int': 2890} |
| `tmpfsRunUserKb` | {'int': 2890} |
| `tmpfsTailnetKb` | {'int': 2890} |
| `tmpfsTotalUsedKb` | {'int': 2890} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2890} |
| `boundedLogPssKb` | {'int': 2890} |
| `boxNodeOtherPssKb` | {'int': 2890} |
| `boxSystemPssKb` | {'int': 2890} |
| `cookiePersistPssKb` | {'int': 2890} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2890} |
| `desktopOtherPssKb` | {'int': 2890} |
| `egressTunnelPssKb` | {'int': 2890} |
| `execDaemonPrimaryPssKb` | {'int': 2890} |
| `execDaemonWindowProcesses` | {'int': 2890} |
| `execDaemonWindowPssKb` | {'int': 2890} |
| `exitWatchPssKb` | {'int': 2890} |
| `kind` | {'str': 2890} |
| `memoryTuning` | {'bool': 2890} |
| `memoryWatchPssKb` | {'int': 2890} |
| `picomPssKb` | {'int': 2890} |
| `playwrightServerPssKb` | {'int': 2890} |
| `playwrightWorkerPssKb` | {'int': 2890} |
| `sandHostPssKb` | {'int': 2890} |
| `sessionSyncPssKb` | {'int': 2890} |
| `storeFusePssKb` | {'int': 2890} |
| `supervisorPssKb` | {'int': 2890} |
| `systemdJournaldPssKb` | {'int': 2890} |
| `systemdOtherPssKb` | {'int': 2890} |
| `trustAnchorsPssKb` | {'int': 2890} |
| `uaGovernorPssKb` | {'int': 2890} |
| `unrecognizedNodeProcesses` | {'int': 2890} |
| `unrecognizedNodePssKb` | {'int': 2890} |
| `unrecognizedOtherPssKb` | {'int': 2890} |
| `webBotAuthPssKb` | {'int': 2890} |
| `websockifyPssKb` | {'int': 2890} |
| `windowRouterPssKb` | {'int': 2890} |
| `x11vncPssKb` | {'int': 2890} |
| `xfcePanelPssKb` | {'int': 2890} |
| `xfwm4PssKb` | {'int': 2890} |
| `xvfbPssKb` | {'int': 2890} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 583} |
| `kind` | {'str': 583} |
| `source` | {'str': 583} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2890 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
