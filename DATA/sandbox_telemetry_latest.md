# sandbox_telemetry_parse — 2026-12-31 01:33:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3946494 lines=5612
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2547 |
| `process_role_sample` | 2547 |
| `store_fuse_start` | 506 |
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
| `chromeBrowserPssKb` | {'int': 2547} |
| `chromeGpuPssKb` | {'int': 2547} |
| `chromeOtherPssKb` | {'int': 2547} |
| `chromeProcesses` | {'int': 2547} |
| `chromeProfiles` | {'int': 2547} |
| `chromeRendererMaxPssKb` | {'int': 2547} |
| `chromeRendererPssKb` | {'int': 2547} |
| `chromeRenderers` | {'int': 2547} |
| `chromeTabs` | {'int': 2547} |
| `chromeTabsProbedProfiles` | {'int': 2547} |
| `chromeUtilityPssKb` | {'int': 2547} |
| `desktopPssKb` | {'int': 2547} |
| `hostPssKb` | {'int': 2547} |
| `initMode` | {'str': 2547} |
| `kind` | {'str': 2547} |
| `memAvailableKb` | {'int': 2547} |
| `memTotalKb` | {'int': 2547} |
| `memoryTuning` | {'bool': 2547} |
| `otherPssKb` | {'int': 2547} |
| `processes` | {'int': 2547} |
| `pssFallbackProcesses` | {'int': 2547} |
| `pssShmemKb` | {'int': 2547} |
| `shmemKb` | {'int': 2547} |
| `systemdProcesses` | {'int': 2547} |
| `systemdPssKb` | {'int': 2547} |
| `tmpfsDevShmKb` | {'int': 2547} |
| `tmpfsOtherKb` | {'int': 2547} |
| `tmpfsRunKb` | {'int': 2547} |
| `tmpfsRunUserKb` | {'int': 2547} |
| `tmpfsTailnetKb` | {'int': 2547} |
| `tmpfsTotalUsedKb` | {'int': 2547} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2547} |
| `boundedLogPssKb` | {'int': 2547} |
| `boxNodeOtherPssKb` | {'int': 2547} |
| `boxSystemPssKb` | {'int': 2547} |
| `cookiePersistPssKb` | {'int': 2547} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2547} |
| `desktopOtherPssKb` | {'int': 2547} |
| `egressTunnelPssKb` | {'int': 2547} |
| `execDaemonPrimaryPssKb` | {'int': 2547} |
| `execDaemonWindowProcesses` | {'int': 2547} |
| `execDaemonWindowPssKb` | {'int': 2547} |
| `exitWatchPssKb` | {'int': 2547} |
| `kind` | {'str': 2547} |
| `memoryTuning` | {'bool': 2547} |
| `memoryWatchPssKb` | {'int': 2547} |
| `picomPssKb` | {'int': 2547} |
| `playwrightServerPssKb` | {'int': 2547} |
| `playwrightWorkerPssKb` | {'int': 2547} |
| `sandHostPssKb` | {'int': 2547} |
| `sessionSyncPssKb` | {'int': 2547} |
| `storeFusePssKb` | {'int': 2547} |
| `supervisorPssKb` | {'int': 2547} |
| `systemdJournaldPssKb` | {'int': 2547} |
| `systemdOtherPssKb` | {'int': 2547} |
| `trustAnchorsPssKb` | {'int': 2547} |
| `uaGovernorPssKb` | {'int': 2547} |
| `unrecognizedNodeProcesses` | {'int': 2547} |
| `unrecognizedNodePssKb` | {'int': 2547} |
| `unrecognizedOtherPssKb` | {'int': 2547} |
| `webBotAuthPssKb` | {'int': 2547} |
| `websockifyPssKb` | {'int': 2547} |
| `windowRouterPssKb` | {'int': 2547} |
| `x11vncPssKb` | {'int': 2547} |
| `xfcePanelPssKb` | {'int': 2547} |
| `xfwm4PssKb` | {'int': 2547} |
| `xvfbPssKb` | {'int': 2547} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 506} |
| `kind` | {'str': 506} |
| `source` | {'str': 506} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2547 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
