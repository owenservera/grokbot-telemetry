# sandbox_telemetry_parse — 2026-12-30 04:18:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2533240 lines=3601
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1635 |
| `process_role_sample` | 1635 |
| `store_fuse_start` | 323 |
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
| `chromeBrowserPssKb` | {'int': 1635} |
| `chromeGpuPssKb` | {'int': 1635} |
| `chromeOtherPssKb` | {'int': 1635} |
| `chromeProcesses` | {'int': 1635} |
| `chromeProfiles` | {'int': 1635} |
| `chromeRendererMaxPssKb` | {'int': 1635} |
| `chromeRendererPssKb` | {'int': 1635} |
| `chromeRenderers` | {'int': 1635} |
| `chromeTabs` | {'int': 1635} |
| `chromeTabsProbedProfiles` | {'int': 1635} |
| `chromeUtilityPssKb` | {'int': 1635} |
| `desktopPssKb` | {'int': 1635} |
| `hostPssKb` | {'int': 1635} |
| `initMode` | {'str': 1635} |
| `kind` | {'str': 1635} |
| `memAvailableKb` | {'int': 1635} |
| `memTotalKb` | {'int': 1635} |
| `memoryTuning` | {'bool': 1635} |
| `otherPssKb` | {'int': 1635} |
| `processes` | {'int': 1635} |
| `pssFallbackProcesses` | {'int': 1635} |
| `pssShmemKb` | {'int': 1635} |
| `shmemKb` | {'int': 1635} |
| `systemdProcesses` | {'int': 1635} |
| `systemdPssKb` | {'int': 1635} |
| `tmpfsDevShmKb` | {'int': 1635} |
| `tmpfsOtherKb` | {'int': 1635} |
| `tmpfsRunKb` | {'int': 1635} |
| `tmpfsRunUserKb` | {'int': 1635} |
| `tmpfsTailnetKb` | {'int': 1635} |
| `tmpfsTotalUsedKb` | {'int': 1635} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1635} |
| `boundedLogPssKb` | {'int': 1635} |
| `boxNodeOtherPssKb` | {'int': 1635} |
| `boxSystemPssKb` | {'int': 1635} |
| `cookiePersistPssKb` | {'int': 1635} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1635} |
| `desktopOtherPssKb` | {'int': 1635} |
| `egressTunnelPssKb` | {'int': 1635} |
| `execDaemonPrimaryPssKb` | {'int': 1635} |
| `execDaemonWindowProcesses` | {'int': 1635} |
| `execDaemonWindowPssKb` | {'int': 1635} |
| `exitWatchPssKb` | {'int': 1635} |
| `kind` | {'str': 1635} |
| `memoryTuning` | {'bool': 1635} |
| `memoryWatchPssKb` | {'int': 1635} |
| `picomPssKb` | {'int': 1635} |
| `playwrightServerPssKb` | {'int': 1635} |
| `playwrightWorkerPssKb` | {'int': 1635} |
| `sandHostPssKb` | {'int': 1635} |
| `sessionSyncPssKb` | {'int': 1635} |
| `storeFusePssKb` | {'int': 1635} |
| `supervisorPssKb` | {'int': 1635} |
| `systemdJournaldPssKb` | {'int': 1635} |
| `systemdOtherPssKb` | {'int': 1635} |
| `trustAnchorsPssKb` | {'int': 1635} |
| `uaGovernorPssKb` | {'int': 1635} |
| `unrecognizedNodeProcesses` | {'int': 1635} |
| `unrecognizedNodePssKb` | {'int': 1635} |
| `unrecognizedOtherPssKb` | {'int': 1635} |
| `webBotAuthPssKb` | {'int': 1635} |
| `websockifyPssKb` | {'int': 1635} |
| `windowRouterPssKb` | {'int': 1635} |
| `x11vncPssKb` | {'int': 1635} |
| `xfcePanelPssKb` | {'int': 1635} |
| `xfwm4PssKb` | {'int': 1635} |
| `xvfbPssKb` | {'int': 1635} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 323} |
| `kind` | {'str': 323} |
| `source` | {'str': 323} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1635 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
