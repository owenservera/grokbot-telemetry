# sandbox_telemetry_parse — 2026-12-31 08:02:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4354324 lines=6196
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2810 |
| `process_role_sample` | 2810 |
| `store_fuse_start` | 564 |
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
| `chromeBrowserPssKb` | {'int': 2810} |
| `chromeGpuPssKb` | {'int': 2810} |
| `chromeOtherPssKb` | {'int': 2810} |
| `chromeProcesses` | {'int': 2810} |
| `chromeProfiles` | {'int': 2810} |
| `chromeRendererMaxPssKb` | {'int': 2810} |
| `chromeRendererPssKb` | {'int': 2810} |
| `chromeRenderers` | {'int': 2810} |
| `chromeTabs` | {'int': 2810} |
| `chromeTabsProbedProfiles` | {'int': 2810} |
| `chromeUtilityPssKb` | {'int': 2810} |
| `desktopPssKb` | {'int': 2810} |
| `hostPssKb` | {'int': 2810} |
| `initMode` | {'str': 2810} |
| `kind` | {'str': 2810} |
| `memAvailableKb` | {'int': 2810} |
| `memTotalKb` | {'int': 2810} |
| `memoryTuning` | {'bool': 2810} |
| `otherPssKb` | {'int': 2810} |
| `processes` | {'int': 2810} |
| `pssFallbackProcesses` | {'int': 2810} |
| `pssShmemKb` | {'int': 2810} |
| `shmemKb` | {'int': 2810} |
| `systemdProcesses` | {'int': 2810} |
| `systemdPssKb` | {'int': 2810} |
| `tmpfsDevShmKb` | {'int': 2810} |
| `tmpfsOtherKb` | {'int': 2810} |
| `tmpfsRunKb` | {'int': 2810} |
| `tmpfsRunUserKb` | {'int': 2810} |
| `tmpfsTailnetKb` | {'int': 2810} |
| `tmpfsTotalUsedKb` | {'int': 2810} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2810} |
| `boundedLogPssKb` | {'int': 2810} |
| `boxNodeOtherPssKb` | {'int': 2810} |
| `boxSystemPssKb` | {'int': 2810} |
| `cookiePersistPssKb` | {'int': 2810} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2810} |
| `desktopOtherPssKb` | {'int': 2810} |
| `egressTunnelPssKb` | {'int': 2810} |
| `execDaemonPrimaryPssKb` | {'int': 2810} |
| `execDaemonWindowProcesses` | {'int': 2810} |
| `execDaemonWindowPssKb` | {'int': 2810} |
| `exitWatchPssKb` | {'int': 2810} |
| `kind` | {'str': 2810} |
| `memoryTuning` | {'bool': 2810} |
| `memoryWatchPssKb` | {'int': 2810} |
| `picomPssKb` | {'int': 2810} |
| `playwrightServerPssKb` | {'int': 2810} |
| `playwrightWorkerPssKb` | {'int': 2810} |
| `sandHostPssKb` | {'int': 2810} |
| `sessionSyncPssKb` | {'int': 2810} |
| `storeFusePssKb` | {'int': 2810} |
| `supervisorPssKb` | {'int': 2810} |
| `systemdJournaldPssKb` | {'int': 2810} |
| `systemdOtherPssKb` | {'int': 2810} |
| `trustAnchorsPssKb` | {'int': 2810} |
| `uaGovernorPssKb` | {'int': 2810} |
| `unrecognizedNodeProcesses` | {'int': 2810} |
| `unrecognizedNodePssKb` | {'int': 2810} |
| `unrecognizedOtherPssKb` | {'int': 2810} |
| `webBotAuthPssKb` | {'int': 2810} |
| `websockifyPssKb` | {'int': 2810} |
| `windowRouterPssKb` | {'int': 2810} |
| `x11vncPssKb` | {'int': 2810} |
| `xfcePanelPssKb` | {'int': 2810} |
| `xfwm4PssKb` | {'int': 2810} |
| `xvfbPssKb` | {'int': 2810} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 564} |
| `kind` | {'str': 564} |
| `source` | {'str': 564} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2810 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
