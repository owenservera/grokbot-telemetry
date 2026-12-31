# sandbox_telemetry_parse — 2026-12-31 21:44:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5232927 lines=7465
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3376 |
| `process_role_sample` | 3376 |
| `store_fuse_start` | 701 |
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
| `chromeBrowserPssKb` | {'int': 3376} |
| `chromeGpuPssKb` | {'int': 3376} |
| `chromeOtherPssKb` | {'int': 3376} |
| `chromeProcesses` | {'int': 3376} |
| `chromeProfiles` | {'int': 3376} |
| `chromeRendererMaxPssKb` | {'int': 3376} |
| `chromeRendererPssKb` | {'int': 3376} |
| `chromeRenderers` | {'int': 3376} |
| `chromeTabs` | {'int': 3376} |
| `chromeTabsProbedProfiles` | {'int': 3376} |
| `chromeUtilityPssKb` | {'int': 3376} |
| `desktopPssKb` | {'int': 3376} |
| `hostPssKb` | {'int': 3376} |
| `initMode` | {'str': 3376} |
| `kind` | {'str': 3376} |
| `memAvailableKb` | {'int': 3376} |
| `memTotalKb` | {'int': 3376} |
| `memoryTuning` | {'bool': 3376} |
| `otherPssKb` | {'int': 3376} |
| `processes` | {'int': 3376} |
| `pssFallbackProcesses` | {'int': 3376} |
| `pssShmemKb` | {'int': 3376} |
| `shmemKb` | {'int': 3376} |
| `systemdProcesses` | {'int': 3376} |
| `systemdPssKb` | {'int': 3376} |
| `tmpfsDevShmKb` | {'int': 3376} |
| `tmpfsOtherKb` | {'int': 3376} |
| `tmpfsRunKb` | {'int': 3376} |
| `tmpfsRunUserKb` | {'int': 3376} |
| `tmpfsTailnetKb` | {'int': 3376} |
| `tmpfsTotalUsedKb` | {'int': 3376} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3376} |
| `boundedLogPssKb` | {'int': 3376} |
| `boxNodeOtherPssKb` | {'int': 3376} |
| `boxSystemPssKb` | {'int': 3376} |
| `cookiePersistPssKb` | {'int': 3376} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3376} |
| `desktopOtherPssKb` | {'int': 3376} |
| `egressTunnelPssKb` | {'int': 3376} |
| `execDaemonPrimaryPssKb` | {'int': 3376} |
| `execDaemonWindowProcesses` | {'int': 3376} |
| `execDaemonWindowPssKb` | {'int': 3376} |
| `exitWatchPssKb` | {'int': 3376} |
| `kind` | {'str': 3376} |
| `memoryTuning` | {'bool': 3376} |
| `memoryWatchPssKb` | {'int': 3376} |
| `picomPssKb` | {'int': 3376} |
| `playwrightServerPssKb` | {'int': 3376} |
| `playwrightWorkerPssKb` | {'int': 3376} |
| `sandHostPssKb` | {'int': 3376} |
| `sessionSyncPssKb` | {'int': 3376} |
| `storeFusePssKb` | {'int': 3376} |
| `supervisorPssKb` | {'int': 3376} |
| `systemdJournaldPssKb` | {'int': 3376} |
| `systemdOtherPssKb` | {'int': 3376} |
| `trustAnchorsPssKb` | {'int': 3376} |
| `uaGovernorPssKb` | {'int': 3376} |
| `unrecognizedNodeProcesses` | {'int': 3376} |
| `unrecognizedNodePssKb` | {'int': 3376} |
| `unrecognizedOtherPssKb` | {'int': 3376} |
| `webBotAuthPssKb` | {'int': 3376} |
| `websockifyPssKb` | {'int': 3376} |
| `windowRouterPssKb` | {'int': 3376} |
| `x11vncPssKb` | {'int': 3376} |
| `xfcePanelPssKb` | {'int': 3376} |
| `xfwm4PssKb` | {'int': 3376} |
| `xvfbPssKb` | {'int': 3376} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 701} |
| `kind` | {'str': 701} |
| `source` | {'str': 701} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3376 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
