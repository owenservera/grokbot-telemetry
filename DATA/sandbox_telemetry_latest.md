# sandbox_telemetry_parse — 2026-12-30 01:47:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2376531 lines=3376
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1534 |
| `process_role_sample` | 1534 |
| `store_fuse_start` | 300 |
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
| `chromeBrowserPssKb` | {'int': 1534} |
| `chromeGpuPssKb` | {'int': 1534} |
| `chromeOtherPssKb` | {'int': 1534} |
| `chromeProcesses` | {'int': 1534} |
| `chromeProfiles` | {'int': 1534} |
| `chromeRendererMaxPssKb` | {'int': 1534} |
| `chromeRendererPssKb` | {'int': 1534} |
| `chromeRenderers` | {'int': 1534} |
| `chromeTabs` | {'int': 1534} |
| `chromeTabsProbedProfiles` | {'int': 1534} |
| `chromeUtilityPssKb` | {'int': 1534} |
| `desktopPssKb` | {'int': 1534} |
| `hostPssKb` | {'int': 1534} |
| `initMode` | {'str': 1534} |
| `kind` | {'str': 1534} |
| `memAvailableKb` | {'int': 1534} |
| `memTotalKb` | {'int': 1534} |
| `memoryTuning` | {'bool': 1534} |
| `otherPssKb` | {'int': 1534} |
| `processes` | {'int': 1534} |
| `pssFallbackProcesses` | {'int': 1534} |
| `pssShmemKb` | {'int': 1534} |
| `shmemKb` | {'int': 1534} |
| `systemdProcesses` | {'int': 1534} |
| `systemdPssKb` | {'int': 1534} |
| `tmpfsDevShmKb` | {'int': 1534} |
| `tmpfsOtherKb` | {'int': 1534} |
| `tmpfsRunKb` | {'int': 1534} |
| `tmpfsRunUserKb` | {'int': 1534} |
| `tmpfsTailnetKb` | {'int': 1534} |
| `tmpfsTotalUsedKb` | {'int': 1534} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1534} |
| `boundedLogPssKb` | {'int': 1534} |
| `boxNodeOtherPssKb` | {'int': 1534} |
| `boxSystemPssKb` | {'int': 1534} |
| `cookiePersistPssKb` | {'int': 1534} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1534} |
| `desktopOtherPssKb` | {'int': 1534} |
| `egressTunnelPssKb` | {'int': 1534} |
| `execDaemonPrimaryPssKb` | {'int': 1534} |
| `execDaemonWindowProcesses` | {'int': 1534} |
| `execDaemonWindowPssKb` | {'int': 1534} |
| `exitWatchPssKb` | {'int': 1534} |
| `kind` | {'str': 1534} |
| `memoryTuning` | {'bool': 1534} |
| `memoryWatchPssKb` | {'int': 1534} |
| `picomPssKb` | {'int': 1534} |
| `playwrightServerPssKb` | {'int': 1534} |
| `playwrightWorkerPssKb` | {'int': 1534} |
| `sandHostPssKb` | {'int': 1534} |
| `sessionSyncPssKb` | {'int': 1534} |
| `storeFusePssKb` | {'int': 1534} |
| `supervisorPssKb` | {'int': 1534} |
| `systemdJournaldPssKb` | {'int': 1534} |
| `systemdOtherPssKb` | {'int': 1534} |
| `trustAnchorsPssKb` | {'int': 1534} |
| `uaGovernorPssKb` | {'int': 1534} |
| `unrecognizedNodeProcesses` | {'int': 1534} |
| `unrecognizedNodePssKb` | {'int': 1534} |
| `unrecognizedOtherPssKb` | {'int': 1534} |
| `webBotAuthPssKb` | {'int': 1534} |
| `websockifyPssKb` | {'int': 1534} |
| `windowRouterPssKb` | {'int': 1534} |
| `x11vncPssKb` | {'int': 1534} |
| `xfcePanelPssKb` | {'int': 1534} |
| `xfwm4PssKb` | {'int': 1534} |
| `xvfbPssKb` | {'int': 1534} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 300} |
| `kind` | {'str': 300} |
| `source` | {'str': 300} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1534 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
