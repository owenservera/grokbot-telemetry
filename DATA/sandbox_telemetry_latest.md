# sandbox_telemetry_parse — 2026-12-31 07:39:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4337302 lines=6172
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2799 |
| `process_role_sample` | 2799 |
| `store_fuse_start` | 562 |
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
| `chromeBrowserPssKb` | {'int': 2799} |
| `chromeGpuPssKb` | {'int': 2799} |
| `chromeOtherPssKb` | {'int': 2799} |
| `chromeProcesses` | {'int': 2799} |
| `chromeProfiles` | {'int': 2799} |
| `chromeRendererMaxPssKb` | {'int': 2799} |
| `chromeRendererPssKb` | {'int': 2799} |
| `chromeRenderers` | {'int': 2799} |
| `chromeTabs` | {'int': 2799} |
| `chromeTabsProbedProfiles` | {'int': 2799} |
| `chromeUtilityPssKb` | {'int': 2799} |
| `desktopPssKb` | {'int': 2799} |
| `hostPssKb` | {'int': 2799} |
| `initMode` | {'str': 2799} |
| `kind` | {'str': 2799} |
| `memAvailableKb` | {'int': 2799} |
| `memTotalKb` | {'int': 2799} |
| `memoryTuning` | {'bool': 2799} |
| `otherPssKb` | {'int': 2799} |
| `processes` | {'int': 2799} |
| `pssFallbackProcesses` | {'int': 2799} |
| `pssShmemKb` | {'int': 2799} |
| `shmemKb` | {'int': 2799} |
| `systemdProcesses` | {'int': 2799} |
| `systemdPssKb` | {'int': 2799} |
| `tmpfsDevShmKb` | {'int': 2799} |
| `tmpfsOtherKb` | {'int': 2799} |
| `tmpfsRunKb` | {'int': 2799} |
| `tmpfsRunUserKb` | {'int': 2799} |
| `tmpfsTailnetKb` | {'int': 2799} |
| `tmpfsTotalUsedKb` | {'int': 2799} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2799} |
| `boundedLogPssKb` | {'int': 2799} |
| `boxNodeOtherPssKb` | {'int': 2799} |
| `boxSystemPssKb` | {'int': 2799} |
| `cookiePersistPssKb` | {'int': 2799} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2799} |
| `desktopOtherPssKb` | {'int': 2799} |
| `egressTunnelPssKb` | {'int': 2799} |
| `execDaemonPrimaryPssKb` | {'int': 2799} |
| `execDaemonWindowProcesses` | {'int': 2799} |
| `execDaemonWindowPssKb` | {'int': 2799} |
| `exitWatchPssKb` | {'int': 2799} |
| `kind` | {'str': 2799} |
| `memoryTuning` | {'bool': 2799} |
| `memoryWatchPssKb` | {'int': 2799} |
| `picomPssKb` | {'int': 2799} |
| `playwrightServerPssKb` | {'int': 2799} |
| `playwrightWorkerPssKb` | {'int': 2799} |
| `sandHostPssKb` | {'int': 2799} |
| `sessionSyncPssKb` | {'int': 2799} |
| `storeFusePssKb` | {'int': 2799} |
| `supervisorPssKb` | {'int': 2799} |
| `systemdJournaldPssKb` | {'int': 2799} |
| `systemdOtherPssKb` | {'int': 2799} |
| `trustAnchorsPssKb` | {'int': 2799} |
| `uaGovernorPssKb` | {'int': 2799} |
| `unrecognizedNodeProcesses` | {'int': 2799} |
| `unrecognizedNodePssKb` | {'int': 2799} |
| `unrecognizedOtherPssKb` | {'int': 2799} |
| `webBotAuthPssKb` | {'int': 2799} |
| `websockifyPssKb` | {'int': 2799} |
| `windowRouterPssKb` | {'int': 2799} |
| `x11vncPssKb` | {'int': 2799} |
| `xfcePanelPssKb` | {'int': 2799} |
| `xfwm4PssKb` | {'int': 2799} |
| `xvfbPssKb` | {'int': 2799} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 562} |
| `kind` | {'str': 562} |
| `source` | {'str': 562} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2799 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
