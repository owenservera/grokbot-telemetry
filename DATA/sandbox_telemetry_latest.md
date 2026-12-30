# sandbox_telemetry_parse — 2026-12-30 17:40:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3434690 lines=4879
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2217 |
| `process_role_sample` | 2217 |
| `store_fuse_start` | 437 |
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
| `chromeBrowserPssKb` | {'int': 2217} |
| `chromeGpuPssKb` | {'int': 2217} |
| `chromeOtherPssKb` | {'int': 2217} |
| `chromeProcesses` | {'int': 2217} |
| `chromeProfiles` | {'int': 2217} |
| `chromeRendererMaxPssKb` | {'int': 2217} |
| `chromeRendererPssKb` | {'int': 2217} |
| `chromeRenderers` | {'int': 2217} |
| `chromeTabs` | {'int': 2217} |
| `chromeTabsProbedProfiles` | {'int': 2217} |
| `chromeUtilityPssKb` | {'int': 2217} |
| `desktopPssKb` | {'int': 2217} |
| `hostPssKb` | {'int': 2217} |
| `initMode` | {'str': 2217} |
| `kind` | {'str': 2217} |
| `memAvailableKb` | {'int': 2217} |
| `memTotalKb` | {'int': 2217} |
| `memoryTuning` | {'bool': 2217} |
| `otherPssKb` | {'int': 2217} |
| `processes` | {'int': 2217} |
| `pssFallbackProcesses` | {'int': 2217} |
| `pssShmemKb` | {'int': 2217} |
| `shmemKb` | {'int': 2217} |
| `systemdProcesses` | {'int': 2217} |
| `systemdPssKb` | {'int': 2217} |
| `tmpfsDevShmKb` | {'int': 2217} |
| `tmpfsOtherKb` | {'int': 2217} |
| `tmpfsRunKb` | {'int': 2217} |
| `tmpfsRunUserKb` | {'int': 2217} |
| `tmpfsTailnetKb` | {'int': 2217} |
| `tmpfsTotalUsedKb` | {'int': 2217} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2217} |
| `boundedLogPssKb` | {'int': 2217} |
| `boxNodeOtherPssKb` | {'int': 2217} |
| `boxSystemPssKb` | {'int': 2217} |
| `cookiePersistPssKb` | {'int': 2217} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2217} |
| `desktopOtherPssKb` | {'int': 2217} |
| `egressTunnelPssKb` | {'int': 2217} |
| `execDaemonPrimaryPssKb` | {'int': 2217} |
| `execDaemonWindowProcesses` | {'int': 2217} |
| `execDaemonWindowPssKb` | {'int': 2217} |
| `exitWatchPssKb` | {'int': 2217} |
| `kind` | {'str': 2217} |
| `memoryTuning` | {'bool': 2217} |
| `memoryWatchPssKb` | {'int': 2217} |
| `picomPssKb` | {'int': 2217} |
| `playwrightServerPssKb` | {'int': 2217} |
| `playwrightWorkerPssKb` | {'int': 2217} |
| `sandHostPssKb` | {'int': 2217} |
| `sessionSyncPssKb` | {'int': 2217} |
| `storeFusePssKb` | {'int': 2217} |
| `supervisorPssKb` | {'int': 2217} |
| `systemdJournaldPssKb` | {'int': 2217} |
| `systemdOtherPssKb` | {'int': 2217} |
| `trustAnchorsPssKb` | {'int': 2217} |
| `uaGovernorPssKb` | {'int': 2217} |
| `unrecognizedNodeProcesses` | {'int': 2217} |
| `unrecognizedNodePssKb` | {'int': 2217} |
| `unrecognizedOtherPssKb` | {'int': 2217} |
| `webBotAuthPssKb` | {'int': 2217} |
| `websockifyPssKb` | {'int': 2217} |
| `windowRouterPssKb` | {'int': 2217} |
| `x11vncPssKb` | {'int': 2217} |
| `xfcePanelPssKb` | {'int': 2217} |
| `xfwm4PssKb` | {'int': 2217} |
| `xvfbPssKb` | {'int': 2217} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 437} |
| `kind` | {'str': 437} |
| `source` | {'str': 437} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2217 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
