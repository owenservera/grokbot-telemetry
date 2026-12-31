# sandbox_telemetry_parse — 2026-12-31 01:42:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3951243 lines=5620
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2550 |
| `process_role_sample` | 2550 |
| `store_fuse_start` | 508 |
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
| `chromeBrowserPssKb` | {'int': 2550} |
| `chromeGpuPssKb` | {'int': 2550} |
| `chromeOtherPssKb` | {'int': 2550} |
| `chromeProcesses` | {'int': 2550} |
| `chromeProfiles` | {'int': 2550} |
| `chromeRendererMaxPssKb` | {'int': 2550} |
| `chromeRendererPssKb` | {'int': 2550} |
| `chromeRenderers` | {'int': 2550} |
| `chromeTabs` | {'int': 2550} |
| `chromeTabsProbedProfiles` | {'int': 2550} |
| `chromeUtilityPssKb` | {'int': 2550} |
| `desktopPssKb` | {'int': 2550} |
| `hostPssKb` | {'int': 2550} |
| `initMode` | {'str': 2550} |
| `kind` | {'str': 2550} |
| `memAvailableKb` | {'int': 2550} |
| `memTotalKb` | {'int': 2550} |
| `memoryTuning` | {'bool': 2550} |
| `otherPssKb` | {'int': 2550} |
| `processes` | {'int': 2550} |
| `pssFallbackProcesses` | {'int': 2550} |
| `pssShmemKb` | {'int': 2550} |
| `shmemKb` | {'int': 2550} |
| `systemdProcesses` | {'int': 2550} |
| `systemdPssKb` | {'int': 2550} |
| `tmpfsDevShmKb` | {'int': 2550} |
| `tmpfsOtherKb` | {'int': 2550} |
| `tmpfsRunKb` | {'int': 2550} |
| `tmpfsRunUserKb` | {'int': 2550} |
| `tmpfsTailnetKb` | {'int': 2550} |
| `tmpfsTotalUsedKb` | {'int': 2550} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2550} |
| `boundedLogPssKb` | {'int': 2550} |
| `boxNodeOtherPssKb` | {'int': 2550} |
| `boxSystemPssKb` | {'int': 2550} |
| `cookiePersistPssKb` | {'int': 2550} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2550} |
| `desktopOtherPssKb` | {'int': 2550} |
| `egressTunnelPssKb` | {'int': 2550} |
| `execDaemonPrimaryPssKb` | {'int': 2550} |
| `execDaemonWindowProcesses` | {'int': 2550} |
| `execDaemonWindowPssKb` | {'int': 2550} |
| `exitWatchPssKb` | {'int': 2550} |
| `kind` | {'str': 2550} |
| `memoryTuning` | {'bool': 2550} |
| `memoryWatchPssKb` | {'int': 2550} |
| `picomPssKb` | {'int': 2550} |
| `playwrightServerPssKb` | {'int': 2550} |
| `playwrightWorkerPssKb` | {'int': 2550} |
| `sandHostPssKb` | {'int': 2550} |
| `sessionSyncPssKb` | {'int': 2550} |
| `storeFusePssKb` | {'int': 2550} |
| `supervisorPssKb` | {'int': 2550} |
| `systemdJournaldPssKb` | {'int': 2550} |
| `systemdOtherPssKb` | {'int': 2550} |
| `trustAnchorsPssKb` | {'int': 2550} |
| `uaGovernorPssKb` | {'int': 2550} |
| `unrecognizedNodeProcesses` | {'int': 2550} |
| `unrecognizedNodePssKb` | {'int': 2550} |
| `unrecognizedOtherPssKb` | {'int': 2550} |
| `webBotAuthPssKb` | {'int': 2550} |
| `websockifyPssKb` | {'int': 2550} |
| `windowRouterPssKb` | {'int': 2550} |
| `x11vncPssKb` | {'int': 2550} |
| `xfcePanelPssKb` | {'int': 2550} |
| `xfwm4PssKb` | {'int': 2550} |
| `xvfbPssKb` | {'int': 2550} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 508} |
| `kind` | {'str': 508} |
| `source` | {'str': 508} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2550 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
