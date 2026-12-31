# sandbox_telemetry_parse — 2026-12-31 05:21:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4185427 lines=5956
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2701 |
| `process_role_sample` | 2701 |
| `store_fuse_start` | 542 |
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
| `chromeBrowserPssKb` | {'int': 2701} |
| `chromeGpuPssKb` | {'int': 2701} |
| `chromeOtherPssKb` | {'int': 2701} |
| `chromeProcesses` | {'int': 2701} |
| `chromeProfiles` | {'int': 2701} |
| `chromeRendererMaxPssKb` | {'int': 2701} |
| `chromeRendererPssKb` | {'int': 2701} |
| `chromeRenderers` | {'int': 2701} |
| `chromeTabs` | {'int': 2701} |
| `chromeTabsProbedProfiles` | {'int': 2701} |
| `chromeUtilityPssKb` | {'int': 2701} |
| `desktopPssKb` | {'int': 2701} |
| `hostPssKb` | {'int': 2701} |
| `initMode` | {'str': 2701} |
| `kind` | {'str': 2701} |
| `memAvailableKb` | {'int': 2701} |
| `memTotalKb` | {'int': 2701} |
| `memoryTuning` | {'bool': 2701} |
| `otherPssKb` | {'int': 2701} |
| `processes` | {'int': 2701} |
| `pssFallbackProcesses` | {'int': 2701} |
| `pssShmemKb` | {'int': 2701} |
| `shmemKb` | {'int': 2701} |
| `systemdProcesses` | {'int': 2701} |
| `systemdPssKb` | {'int': 2701} |
| `tmpfsDevShmKb` | {'int': 2701} |
| `tmpfsOtherKb` | {'int': 2701} |
| `tmpfsRunKb` | {'int': 2701} |
| `tmpfsRunUserKb` | {'int': 2701} |
| `tmpfsTailnetKb` | {'int': 2701} |
| `tmpfsTotalUsedKb` | {'int': 2701} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2701} |
| `boundedLogPssKb` | {'int': 2701} |
| `boxNodeOtherPssKb` | {'int': 2701} |
| `boxSystemPssKb` | {'int': 2701} |
| `cookiePersistPssKb` | {'int': 2701} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2701} |
| `desktopOtherPssKb` | {'int': 2701} |
| `egressTunnelPssKb` | {'int': 2701} |
| `execDaemonPrimaryPssKb` | {'int': 2701} |
| `execDaemonWindowProcesses` | {'int': 2701} |
| `execDaemonWindowPssKb` | {'int': 2701} |
| `exitWatchPssKb` | {'int': 2701} |
| `kind` | {'str': 2701} |
| `memoryTuning` | {'bool': 2701} |
| `memoryWatchPssKb` | {'int': 2701} |
| `picomPssKb` | {'int': 2701} |
| `playwrightServerPssKb` | {'int': 2701} |
| `playwrightWorkerPssKb` | {'int': 2701} |
| `sandHostPssKb` | {'int': 2701} |
| `sessionSyncPssKb` | {'int': 2701} |
| `storeFusePssKb` | {'int': 2701} |
| `supervisorPssKb` | {'int': 2701} |
| `systemdJournaldPssKb` | {'int': 2701} |
| `systemdOtherPssKb` | {'int': 2701} |
| `trustAnchorsPssKb` | {'int': 2701} |
| `uaGovernorPssKb` | {'int': 2701} |
| `unrecognizedNodeProcesses` | {'int': 2701} |
| `unrecognizedNodePssKb` | {'int': 2701} |
| `unrecognizedOtherPssKb` | {'int': 2701} |
| `webBotAuthPssKb` | {'int': 2701} |
| `websockifyPssKb` | {'int': 2701} |
| `windowRouterPssKb` | {'int': 2701} |
| `x11vncPssKb` | {'int': 2701} |
| `xfcePanelPssKb` | {'int': 2701} |
| `xfwm4PssKb` | {'int': 2701} |
| `xvfbPssKb` | {'int': 2701} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 542} |
| `kind` | {'str': 542} |
| `source` | {'str': 542} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2701 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
