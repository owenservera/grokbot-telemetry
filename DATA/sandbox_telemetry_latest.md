# sandbox_telemetry_parse — 2026-12-30 22:12:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3732442 lines=5305
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2409 |
| `process_role_sample` | 2409 |
| `store_fuse_start` | 475 |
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
| `chromeBrowserPssKb` | {'int': 2409} |
| `chromeGpuPssKb` | {'int': 2409} |
| `chromeOtherPssKb` | {'int': 2409} |
| `chromeProcesses` | {'int': 2409} |
| `chromeProfiles` | {'int': 2409} |
| `chromeRendererMaxPssKb` | {'int': 2409} |
| `chromeRendererPssKb` | {'int': 2409} |
| `chromeRenderers` | {'int': 2409} |
| `chromeTabs` | {'int': 2409} |
| `chromeTabsProbedProfiles` | {'int': 2409} |
| `chromeUtilityPssKb` | {'int': 2409} |
| `desktopPssKb` | {'int': 2409} |
| `hostPssKb` | {'int': 2409} |
| `initMode` | {'str': 2409} |
| `kind` | {'str': 2409} |
| `memAvailableKb` | {'int': 2409} |
| `memTotalKb` | {'int': 2409} |
| `memoryTuning` | {'bool': 2409} |
| `otherPssKb` | {'int': 2409} |
| `processes` | {'int': 2409} |
| `pssFallbackProcesses` | {'int': 2409} |
| `pssShmemKb` | {'int': 2409} |
| `shmemKb` | {'int': 2409} |
| `systemdProcesses` | {'int': 2409} |
| `systemdPssKb` | {'int': 2409} |
| `tmpfsDevShmKb` | {'int': 2409} |
| `tmpfsOtherKb` | {'int': 2409} |
| `tmpfsRunKb` | {'int': 2409} |
| `tmpfsRunUserKb` | {'int': 2409} |
| `tmpfsTailnetKb` | {'int': 2409} |
| `tmpfsTotalUsedKb` | {'int': 2409} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2409} |
| `boundedLogPssKb` | {'int': 2409} |
| `boxNodeOtherPssKb` | {'int': 2409} |
| `boxSystemPssKb` | {'int': 2409} |
| `cookiePersistPssKb` | {'int': 2409} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2409} |
| `desktopOtherPssKb` | {'int': 2409} |
| `egressTunnelPssKb` | {'int': 2409} |
| `execDaemonPrimaryPssKb` | {'int': 2409} |
| `execDaemonWindowProcesses` | {'int': 2409} |
| `execDaemonWindowPssKb` | {'int': 2409} |
| `exitWatchPssKb` | {'int': 2409} |
| `kind` | {'str': 2409} |
| `memoryTuning` | {'bool': 2409} |
| `memoryWatchPssKb` | {'int': 2409} |
| `picomPssKb` | {'int': 2409} |
| `playwrightServerPssKb` | {'int': 2409} |
| `playwrightWorkerPssKb` | {'int': 2409} |
| `sandHostPssKb` | {'int': 2409} |
| `sessionSyncPssKb` | {'int': 2409} |
| `storeFusePssKb` | {'int': 2409} |
| `supervisorPssKb` | {'int': 2409} |
| `systemdJournaldPssKb` | {'int': 2409} |
| `systemdOtherPssKb` | {'int': 2409} |
| `trustAnchorsPssKb` | {'int': 2409} |
| `uaGovernorPssKb` | {'int': 2409} |
| `unrecognizedNodeProcesses` | {'int': 2409} |
| `unrecognizedNodePssKb` | {'int': 2409} |
| `unrecognizedOtherPssKb` | {'int': 2409} |
| `webBotAuthPssKb` | {'int': 2409} |
| `websockifyPssKb` | {'int': 2409} |
| `windowRouterPssKb` | {'int': 2409} |
| `x11vncPssKb` | {'int': 2409} |
| `xfcePanelPssKb` | {'int': 2409} |
| `xfwm4PssKb` | {'int': 2409} |
| `xvfbPssKb` | {'int': 2409} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 475} |
| `kind` | {'str': 475} |
| `source` | {'str': 475} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2409 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
