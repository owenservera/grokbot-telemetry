# sandbox_telemetry_parse — 2026-12-30 23:53:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3845601 lines=5466
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2482 |
| `process_role_sample` | 2482 |
| `store_fuse_start` | 490 |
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
| `chromeBrowserPssKb` | {'int': 2482} |
| `chromeGpuPssKb` | {'int': 2482} |
| `chromeOtherPssKb` | {'int': 2482} |
| `chromeProcesses` | {'int': 2482} |
| `chromeProfiles` | {'int': 2482} |
| `chromeRendererMaxPssKb` | {'int': 2482} |
| `chromeRendererPssKb` | {'int': 2482} |
| `chromeRenderers` | {'int': 2482} |
| `chromeTabs` | {'int': 2482} |
| `chromeTabsProbedProfiles` | {'int': 2482} |
| `chromeUtilityPssKb` | {'int': 2482} |
| `desktopPssKb` | {'int': 2482} |
| `hostPssKb` | {'int': 2482} |
| `initMode` | {'str': 2482} |
| `kind` | {'str': 2482} |
| `memAvailableKb` | {'int': 2482} |
| `memTotalKb` | {'int': 2482} |
| `memoryTuning` | {'bool': 2482} |
| `otherPssKb` | {'int': 2482} |
| `processes` | {'int': 2482} |
| `pssFallbackProcesses` | {'int': 2482} |
| `pssShmemKb` | {'int': 2482} |
| `shmemKb` | {'int': 2482} |
| `systemdProcesses` | {'int': 2482} |
| `systemdPssKb` | {'int': 2482} |
| `tmpfsDevShmKb` | {'int': 2482} |
| `tmpfsOtherKb` | {'int': 2482} |
| `tmpfsRunKb` | {'int': 2482} |
| `tmpfsRunUserKb` | {'int': 2482} |
| `tmpfsTailnetKb` | {'int': 2482} |
| `tmpfsTotalUsedKb` | {'int': 2482} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2482} |
| `boundedLogPssKb` | {'int': 2482} |
| `boxNodeOtherPssKb` | {'int': 2482} |
| `boxSystemPssKb` | {'int': 2482} |
| `cookiePersistPssKb` | {'int': 2482} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2482} |
| `desktopOtherPssKb` | {'int': 2482} |
| `egressTunnelPssKb` | {'int': 2482} |
| `execDaemonPrimaryPssKb` | {'int': 2482} |
| `execDaemonWindowProcesses` | {'int': 2482} |
| `execDaemonWindowPssKb` | {'int': 2482} |
| `exitWatchPssKb` | {'int': 2482} |
| `kind` | {'str': 2482} |
| `memoryTuning` | {'bool': 2482} |
| `memoryWatchPssKb` | {'int': 2482} |
| `picomPssKb` | {'int': 2482} |
| `playwrightServerPssKb` | {'int': 2482} |
| `playwrightWorkerPssKb` | {'int': 2482} |
| `sandHostPssKb` | {'int': 2482} |
| `sessionSyncPssKb` | {'int': 2482} |
| `storeFusePssKb` | {'int': 2482} |
| `supervisorPssKb` | {'int': 2482} |
| `systemdJournaldPssKb` | {'int': 2482} |
| `systemdOtherPssKb` | {'int': 2482} |
| `trustAnchorsPssKb` | {'int': 2482} |
| `uaGovernorPssKb` | {'int': 2482} |
| `unrecognizedNodeProcesses` | {'int': 2482} |
| `unrecognizedNodePssKb` | {'int': 2482} |
| `unrecognizedOtherPssKb` | {'int': 2482} |
| `webBotAuthPssKb` | {'int': 2482} |
| `websockifyPssKb` | {'int': 2482} |
| `windowRouterPssKb` | {'int': 2482} |
| `x11vncPssKb` | {'int': 2482} |
| `xfcePanelPssKb` | {'int': 2482} |
| `xfwm4PssKb` | {'int': 2482} |
| `xvfbPssKb` | {'int': 2482} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 490} |
| `kind` | {'str': 490} |
| `source` | {'str': 490} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2482 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
