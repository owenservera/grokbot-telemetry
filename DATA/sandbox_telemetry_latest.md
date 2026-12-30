# sandbox_telemetry_parse — 2026-12-30 13:19:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3152385 lines=4474
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2035 |
| `process_role_sample` | 2035 |
| `store_fuse_start` | 396 |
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
| `chromeBrowserPssKb` | {'int': 2035} |
| `chromeGpuPssKb` | {'int': 2035} |
| `chromeOtherPssKb` | {'int': 2035} |
| `chromeProcesses` | {'int': 2035} |
| `chromeProfiles` | {'int': 2035} |
| `chromeRendererMaxPssKb` | {'int': 2035} |
| `chromeRendererPssKb` | {'int': 2035} |
| `chromeRenderers` | {'int': 2035} |
| `chromeTabs` | {'int': 2035} |
| `chromeTabsProbedProfiles` | {'int': 2035} |
| `chromeUtilityPssKb` | {'int': 2035} |
| `desktopPssKb` | {'int': 2035} |
| `hostPssKb` | {'int': 2035} |
| `initMode` | {'str': 2035} |
| `kind` | {'str': 2035} |
| `memAvailableKb` | {'int': 2035} |
| `memTotalKb` | {'int': 2035} |
| `memoryTuning` | {'bool': 2035} |
| `otherPssKb` | {'int': 2035} |
| `processes` | {'int': 2035} |
| `pssFallbackProcesses` | {'int': 2035} |
| `pssShmemKb` | {'int': 2035} |
| `shmemKb` | {'int': 2035} |
| `systemdProcesses` | {'int': 2035} |
| `systemdPssKb` | {'int': 2035} |
| `tmpfsDevShmKb` | {'int': 2035} |
| `tmpfsOtherKb` | {'int': 2035} |
| `tmpfsRunKb` | {'int': 2035} |
| `tmpfsRunUserKb` | {'int': 2035} |
| `tmpfsTailnetKb` | {'int': 2035} |
| `tmpfsTotalUsedKb` | {'int': 2035} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2035} |
| `boundedLogPssKb` | {'int': 2035} |
| `boxNodeOtherPssKb` | {'int': 2035} |
| `boxSystemPssKb` | {'int': 2035} |
| `cookiePersistPssKb` | {'int': 2035} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2035} |
| `desktopOtherPssKb` | {'int': 2035} |
| `egressTunnelPssKb` | {'int': 2035} |
| `execDaemonPrimaryPssKb` | {'int': 2035} |
| `execDaemonWindowProcesses` | {'int': 2035} |
| `execDaemonWindowPssKb` | {'int': 2035} |
| `exitWatchPssKb` | {'int': 2035} |
| `kind` | {'str': 2035} |
| `memoryTuning` | {'bool': 2035} |
| `memoryWatchPssKb` | {'int': 2035} |
| `picomPssKb` | {'int': 2035} |
| `playwrightServerPssKb` | {'int': 2035} |
| `playwrightWorkerPssKb` | {'int': 2035} |
| `sandHostPssKb` | {'int': 2035} |
| `sessionSyncPssKb` | {'int': 2035} |
| `storeFusePssKb` | {'int': 2035} |
| `supervisorPssKb` | {'int': 2035} |
| `systemdJournaldPssKb` | {'int': 2035} |
| `systemdOtherPssKb` | {'int': 2035} |
| `trustAnchorsPssKb` | {'int': 2035} |
| `uaGovernorPssKb` | {'int': 2035} |
| `unrecognizedNodeProcesses` | {'int': 2035} |
| `unrecognizedNodePssKb` | {'int': 2035} |
| `unrecognizedOtherPssKb` | {'int': 2035} |
| `webBotAuthPssKb` | {'int': 2035} |
| `websockifyPssKb` | {'int': 2035} |
| `windowRouterPssKb` | {'int': 2035} |
| `x11vncPssKb` | {'int': 2035} |
| `xfcePanelPssKb` | {'int': 2035} |
| `xfwm4PssKb` | {'int': 2035} |
| `xvfbPssKb` | {'int': 2035} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 396} |
| `kind` | {'str': 396} |
| `source` | {'str': 396} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2035 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
