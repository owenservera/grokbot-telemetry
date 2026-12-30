# sandbox_telemetry_parse — 2026-12-30 10:03:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2936905 lines=4167
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1896 |
| `process_role_sample` | 1896 |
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
| `chromeBrowserPssKb` | {'int': 1896} |
| `chromeGpuPssKb` | {'int': 1896} |
| `chromeOtherPssKb` | {'int': 1896} |
| `chromeProcesses` | {'int': 1896} |
| `chromeProfiles` | {'int': 1896} |
| `chromeRendererMaxPssKb` | {'int': 1896} |
| `chromeRendererPssKb` | {'int': 1896} |
| `chromeRenderers` | {'int': 1896} |
| `chromeTabs` | {'int': 1896} |
| `chromeTabsProbedProfiles` | {'int': 1896} |
| `chromeUtilityPssKb` | {'int': 1896} |
| `desktopPssKb` | {'int': 1896} |
| `hostPssKb` | {'int': 1896} |
| `initMode` | {'str': 1896} |
| `kind` | {'str': 1896} |
| `memAvailableKb` | {'int': 1896} |
| `memTotalKb` | {'int': 1896} |
| `memoryTuning` | {'bool': 1896} |
| `otherPssKb` | {'int': 1896} |
| `processes` | {'int': 1896} |
| `pssFallbackProcesses` | {'int': 1896} |
| `pssShmemKb` | {'int': 1896} |
| `shmemKb` | {'int': 1896} |
| `systemdProcesses` | {'int': 1896} |
| `systemdPssKb` | {'int': 1896} |
| `tmpfsDevShmKb` | {'int': 1896} |
| `tmpfsOtherKb` | {'int': 1896} |
| `tmpfsRunKb` | {'int': 1896} |
| `tmpfsRunUserKb` | {'int': 1896} |
| `tmpfsTailnetKb` | {'int': 1896} |
| `tmpfsTotalUsedKb` | {'int': 1896} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1896} |
| `boundedLogPssKb` | {'int': 1896} |
| `boxNodeOtherPssKb` | {'int': 1896} |
| `boxSystemPssKb` | {'int': 1896} |
| `cookiePersistPssKb` | {'int': 1896} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1896} |
| `desktopOtherPssKb` | {'int': 1896} |
| `egressTunnelPssKb` | {'int': 1896} |
| `execDaemonPrimaryPssKb` | {'int': 1896} |
| `execDaemonWindowProcesses` | {'int': 1896} |
| `execDaemonWindowPssKb` | {'int': 1896} |
| `exitWatchPssKb` | {'int': 1896} |
| `kind` | {'str': 1896} |
| `memoryTuning` | {'bool': 1896} |
| `memoryWatchPssKb` | {'int': 1896} |
| `picomPssKb` | {'int': 1896} |
| `playwrightServerPssKb` | {'int': 1896} |
| `playwrightWorkerPssKb` | {'int': 1896} |
| `sandHostPssKb` | {'int': 1896} |
| `sessionSyncPssKb` | {'int': 1896} |
| `storeFusePssKb` | {'int': 1896} |
| `supervisorPssKb` | {'int': 1896} |
| `systemdJournaldPssKb` | {'int': 1896} |
| `systemdOtherPssKb` | {'int': 1896} |
| `trustAnchorsPssKb` | {'int': 1896} |
| `uaGovernorPssKb` | {'int': 1896} |
| `unrecognizedNodeProcesses` | {'int': 1896} |
| `unrecognizedNodePssKb` | {'int': 1896} |
| `unrecognizedOtherPssKb` | {'int': 1896} |
| `webBotAuthPssKb` | {'int': 1896} |
| `websockifyPssKb` | {'int': 1896} |
| `windowRouterPssKb` | {'int': 1896} |
| `x11vncPssKb` | {'int': 1896} |
| `xfcePanelPssKb` | {'int': 1896} |
| `xfwm4PssKb` | {'int': 1896} |
| `xvfbPssKb` | {'int': 1896} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 367} |
| `kind` | {'str': 367} |
| `source` | {'str': 367} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1896 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
