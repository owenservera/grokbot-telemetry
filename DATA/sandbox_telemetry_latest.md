# sandbox_telemetry_parse — 2026-12-31 01:13:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3923196 lines=5578
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2532 |
| `process_role_sample` | 2532 |
| `store_fuse_start` | 502 |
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
| `chromeBrowserPssKb` | {'int': 2532} |
| `chromeGpuPssKb` | {'int': 2532} |
| `chromeOtherPssKb` | {'int': 2532} |
| `chromeProcesses` | {'int': 2532} |
| `chromeProfiles` | {'int': 2532} |
| `chromeRendererMaxPssKb` | {'int': 2532} |
| `chromeRendererPssKb` | {'int': 2532} |
| `chromeRenderers` | {'int': 2532} |
| `chromeTabs` | {'int': 2532} |
| `chromeTabsProbedProfiles` | {'int': 2532} |
| `chromeUtilityPssKb` | {'int': 2532} |
| `desktopPssKb` | {'int': 2532} |
| `hostPssKb` | {'int': 2532} |
| `initMode` | {'str': 2532} |
| `kind` | {'str': 2532} |
| `memAvailableKb` | {'int': 2532} |
| `memTotalKb` | {'int': 2532} |
| `memoryTuning` | {'bool': 2532} |
| `otherPssKb` | {'int': 2532} |
| `processes` | {'int': 2532} |
| `pssFallbackProcesses` | {'int': 2532} |
| `pssShmemKb` | {'int': 2532} |
| `shmemKb` | {'int': 2532} |
| `systemdProcesses` | {'int': 2532} |
| `systemdPssKb` | {'int': 2532} |
| `tmpfsDevShmKb` | {'int': 2532} |
| `tmpfsOtherKb` | {'int': 2532} |
| `tmpfsRunKb` | {'int': 2532} |
| `tmpfsRunUserKb` | {'int': 2532} |
| `tmpfsTailnetKb` | {'int': 2532} |
| `tmpfsTotalUsedKb` | {'int': 2532} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2532} |
| `boundedLogPssKb` | {'int': 2532} |
| `boxNodeOtherPssKb` | {'int': 2532} |
| `boxSystemPssKb` | {'int': 2532} |
| `cookiePersistPssKb` | {'int': 2532} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2532} |
| `desktopOtherPssKb` | {'int': 2532} |
| `egressTunnelPssKb` | {'int': 2532} |
| `execDaemonPrimaryPssKb` | {'int': 2532} |
| `execDaemonWindowProcesses` | {'int': 2532} |
| `execDaemonWindowPssKb` | {'int': 2532} |
| `exitWatchPssKb` | {'int': 2532} |
| `kind` | {'str': 2532} |
| `memoryTuning` | {'bool': 2532} |
| `memoryWatchPssKb` | {'int': 2532} |
| `picomPssKb` | {'int': 2532} |
| `playwrightServerPssKb` | {'int': 2532} |
| `playwrightWorkerPssKb` | {'int': 2532} |
| `sandHostPssKb` | {'int': 2532} |
| `sessionSyncPssKb` | {'int': 2532} |
| `storeFusePssKb` | {'int': 2532} |
| `supervisorPssKb` | {'int': 2532} |
| `systemdJournaldPssKb` | {'int': 2532} |
| `systemdOtherPssKb` | {'int': 2532} |
| `trustAnchorsPssKb` | {'int': 2532} |
| `uaGovernorPssKb` | {'int': 2532} |
| `unrecognizedNodeProcesses` | {'int': 2532} |
| `unrecognizedNodePssKb` | {'int': 2532} |
| `unrecognizedOtherPssKb` | {'int': 2532} |
| `webBotAuthPssKb` | {'int': 2532} |
| `websockifyPssKb` | {'int': 2532} |
| `windowRouterPssKb` | {'int': 2532} |
| `x11vncPssKb` | {'int': 2532} |
| `xfcePanelPssKb` | {'int': 2532} |
| `xfwm4PssKb` | {'int': 2532} |
| `xvfbPssKb` | {'int': 2532} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 502} |
| `kind` | {'str': 502} |
| `source` | {'str': 502} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2532 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
