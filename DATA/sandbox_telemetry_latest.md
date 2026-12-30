# sandbox_telemetry_parse — 2026-12-30 22:35:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3758848 lines=5343
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2426 |
| `process_role_sample` | 2426 |
| `store_fuse_start` | 479 |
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
| `chromeBrowserPssKb` | {'int': 2426} |
| `chromeGpuPssKb` | {'int': 2426} |
| `chromeOtherPssKb` | {'int': 2426} |
| `chromeProcesses` | {'int': 2426} |
| `chromeProfiles` | {'int': 2426} |
| `chromeRendererMaxPssKb` | {'int': 2426} |
| `chromeRendererPssKb` | {'int': 2426} |
| `chromeRenderers` | {'int': 2426} |
| `chromeTabs` | {'int': 2426} |
| `chromeTabsProbedProfiles` | {'int': 2426} |
| `chromeUtilityPssKb` | {'int': 2426} |
| `desktopPssKb` | {'int': 2426} |
| `hostPssKb` | {'int': 2426} |
| `initMode` | {'str': 2426} |
| `kind` | {'str': 2426} |
| `memAvailableKb` | {'int': 2426} |
| `memTotalKb` | {'int': 2426} |
| `memoryTuning` | {'bool': 2426} |
| `otherPssKb` | {'int': 2426} |
| `processes` | {'int': 2426} |
| `pssFallbackProcesses` | {'int': 2426} |
| `pssShmemKb` | {'int': 2426} |
| `shmemKb` | {'int': 2426} |
| `systemdProcesses` | {'int': 2426} |
| `systemdPssKb` | {'int': 2426} |
| `tmpfsDevShmKb` | {'int': 2426} |
| `tmpfsOtherKb` | {'int': 2426} |
| `tmpfsRunKb` | {'int': 2426} |
| `tmpfsRunUserKb` | {'int': 2426} |
| `tmpfsTailnetKb` | {'int': 2426} |
| `tmpfsTotalUsedKb` | {'int': 2426} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2426} |
| `boundedLogPssKb` | {'int': 2426} |
| `boxNodeOtherPssKb` | {'int': 2426} |
| `boxSystemPssKb` | {'int': 2426} |
| `cookiePersistPssKb` | {'int': 2426} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2426} |
| `desktopOtherPssKb` | {'int': 2426} |
| `egressTunnelPssKb` | {'int': 2426} |
| `execDaemonPrimaryPssKb` | {'int': 2426} |
| `execDaemonWindowProcesses` | {'int': 2426} |
| `execDaemonWindowPssKb` | {'int': 2426} |
| `exitWatchPssKb` | {'int': 2426} |
| `kind` | {'str': 2426} |
| `memoryTuning` | {'bool': 2426} |
| `memoryWatchPssKb` | {'int': 2426} |
| `picomPssKb` | {'int': 2426} |
| `playwrightServerPssKb` | {'int': 2426} |
| `playwrightWorkerPssKb` | {'int': 2426} |
| `sandHostPssKb` | {'int': 2426} |
| `sessionSyncPssKb` | {'int': 2426} |
| `storeFusePssKb` | {'int': 2426} |
| `supervisorPssKb` | {'int': 2426} |
| `systemdJournaldPssKb` | {'int': 2426} |
| `systemdOtherPssKb` | {'int': 2426} |
| `trustAnchorsPssKb` | {'int': 2426} |
| `uaGovernorPssKb` | {'int': 2426} |
| `unrecognizedNodeProcesses` | {'int': 2426} |
| `unrecognizedNodePssKb` | {'int': 2426} |
| `unrecognizedOtherPssKb` | {'int': 2426} |
| `webBotAuthPssKb` | {'int': 2426} |
| `websockifyPssKb` | {'int': 2426} |
| `windowRouterPssKb` | {'int': 2426} |
| `x11vncPssKb` | {'int': 2426} |
| `xfcePanelPssKb` | {'int': 2426} |
| `xfwm4PssKb` | {'int': 2426} |
| `xvfbPssKb` | {'int': 2426} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 479} |
| `kind` | {'str': 479} |
| `source` | {'str': 479} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2426 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
