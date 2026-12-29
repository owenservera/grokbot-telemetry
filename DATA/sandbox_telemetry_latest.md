# sandbox_telemetry_parse — 2026-12-29 08:49:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1238763 lines=1768
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 799 |
| `process_role_sample` | 799 |
| `store_fuse_start` | 162 |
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
| `chromeBrowserPssKb` | {'int': 799} |
| `chromeGpuPssKb` | {'int': 799} |
| `chromeOtherPssKb` | {'int': 799} |
| `chromeProcesses` | {'int': 799} |
| `chromeProfiles` | {'int': 799} |
| `chromeRendererMaxPssKb` | {'int': 799} |
| `chromeRendererPssKb` | {'int': 799} |
| `chromeRenderers` | {'int': 799} |
| `chromeTabs` | {'int': 799} |
| `chromeTabsProbedProfiles` | {'int': 799} |
| `chromeUtilityPssKb` | {'int': 799} |
| `desktopPssKb` | {'int': 799} |
| `hostPssKb` | {'int': 799} |
| `initMode` | {'str': 799} |
| `kind` | {'str': 799} |
| `memAvailableKb` | {'int': 799} |
| `memTotalKb` | {'int': 799} |
| `memoryTuning` | {'bool': 799} |
| `otherPssKb` | {'int': 799} |
| `processes` | {'int': 799} |
| `pssFallbackProcesses` | {'int': 799} |
| `pssShmemKb` | {'int': 799} |
| `shmemKb` | {'int': 799} |
| `systemdProcesses` | {'int': 799} |
| `systemdPssKb` | {'int': 799} |
| `tmpfsDevShmKb` | {'int': 799} |
| `tmpfsOtherKb` | {'int': 799} |
| `tmpfsRunKb` | {'int': 799} |
| `tmpfsRunUserKb` | {'int': 799} |
| `tmpfsTailnetKb` | {'int': 799} |
| `tmpfsTotalUsedKb` | {'int': 799} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 799} |
| `boundedLogPssKb` | {'int': 799} |
| `boxNodeOtherPssKb` | {'int': 799} |
| `boxSystemPssKb` | {'int': 799} |
| `cookiePersistPssKb` | {'int': 799} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 799} |
| `desktopOtherPssKb` | {'int': 799} |
| `egressTunnelPssKb` | {'int': 799} |
| `execDaemonPrimaryPssKb` | {'int': 799} |
| `execDaemonWindowProcesses` | {'int': 799} |
| `execDaemonWindowPssKb` | {'int': 799} |
| `exitWatchPssKb` | {'int': 799} |
| `kind` | {'str': 799} |
| `memoryTuning` | {'bool': 799} |
| `memoryWatchPssKb` | {'int': 799} |
| `picomPssKb` | {'int': 799} |
| `playwrightServerPssKb` | {'int': 799} |
| `playwrightWorkerPssKb` | {'int': 799} |
| `sandHostPssKb` | {'int': 799} |
| `sessionSyncPssKb` | {'int': 799} |
| `storeFusePssKb` | {'int': 799} |
| `supervisorPssKb` | {'int': 799} |
| `systemdJournaldPssKb` | {'int': 799} |
| `systemdOtherPssKb` | {'int': 799} |
| `trustAnchorsPssKb` | {'int': 799} |
| `uaGovernorPssKb` | {'int': 799} |
| `unrecognizedNodeProcesses` | {'int': 799} |
| `unrecognizedNodePssKb` | {'int': 799} |
| `unrecognizedOtherPssKb` | {'int': 799} |
| `webBotAuthPssKb` | {'int': 799} |
| `websockifyPssKb` | {'int': 799} |
| `windowRouterPssKb` | {'int': 799} |
| `x11vncPssKb` | {'int': 799} |
| `xfcePanelPssKb` | {'int': 799} |
| `xfwm4PssKb` | {'int': 799} |
| `xvfbPssKb` | {'int': 799} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 162} |
| `kind` | {'str': 162} |
| `source` | {'str': 162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=799 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
