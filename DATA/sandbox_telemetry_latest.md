# sandbox_telemetry_parse — 2026-12-31 15:19:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4838181 lines=6889
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3122 |
| `process_role_sample` | 3122 |
| `store_fuse_start` | 633 |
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
| `chromeBrowserPssKb` | {'int': 3122} |
| `chromeGpuPssKb` | {'int': 3122} |
| `chromeOtherPssKb` | {'int': 3122} |
| `chromeProcesses` | {'int': 3122} |
| `chromeProfiles` | {'int': 3122} |
| `chromeRendererMaxPssKb` | {'int': 3122} |
| `chromeRendererPssKb` | {'int': 3122} |
| `chromeRenderers` | {'int': 3122} |
| `chromeTabs` | {'int': 3122} |
| `chromeTabsProbedProfiles` | {'int': 3122} |
| `chromeUtilityPssKb` | {'int': 3122} |
| `desktopPssKb` | {'int': 3122} |
| `hostPssKb` | {'int': 3122} |
| `initMode` | {'str': 3122} |
| `kind` | {'str': 3122} |
| `memAvailableKb` | {'int': 3122} |
| `memTotalKb` | {'int': 3122} |
| `memoryTuning` | {'bool': 3122} |
| `otherPssKb` | {'int': 3122} |
| `processes` | {'int': 3122} |
| `pssFallbackProcesses` | {'int': 3122} |
| `pssShmemKb` | {'int': 3122} |
| `shmemKb` | {'int': 3122} |
| `systemdProcesses` | {'int': 3122} |
| `systemdPssKb` | {'int': 3122} |
| `tmpfsDevShmKb` | {'int': 3122} |
| `tmpfsOtherKb` | {'int': 3122} |
| `tmpfsRunKb` | {'int': 3122} |
| `tmpfsRunUserKb` | {'int': 3122} |
| `tmpfsTailnetKb` | {'int': 3122} |
| `tmpfsTotalUsedKb` | {'int': 3122} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3122} |
| `boundedLogPssKb` | {'int': 3122} |
| `boxNodeOtherPssKb` | {'int': 3122} |
| `boxSystemPssKb` | {'int': 3122} |
| `cookiePersistPssKb` | {'int': 3122} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3122} |
| `desktopOtherPssKb` | {'int': 3122} |
| `egressTunnelPssKb` | {'int': 3122} |
| `execDaemonPrimaryPssKb` | {'int': 3122} |
| `execDaemonWindowProcesses` | {'int': 3122} |
| `execDaemonWindowPssKb` | {'int': 3122} |
| `exitWatchPssKb` | {'int': 3122} |
| `kind` | {'str': 3122} |
| `memoryTuning` | {'bool': 3122} |
| `memoryWatchPssKb` | {'int': 3122} |
| `picomPssKb` | {'int': 3122} |
| `playwrightServerPssKb` | {'int': 3122} |
| `playwrightWorkerPssKb` | {'int': 3122} |
| `sandHostPssKb` | {'int': 3122} |
| `sessionSyncPssKb` | {'int': 3122} |
| `storeFusePssKb` | {'int': 3122} |
| `supervisorPssKb` | {'int': 3122} |
| `systemdJournaldPssKb` | {'int': 3122} |
| `systemdOtherPssKb` | {'int': 3122} |
| `trustAnchorsPssKb` | {'int': 3122} |
| `uaGovernorPssKb` | {'int': 3122} |
| `unrecognizedNodeProcesses` | {'int': 3122} |
| `unrecognizedNodePssKb` | {'int': 3122} |
| `unrecognizedOtherPssKb` | {'int': 3122} |
| `webBotAuthPssKb` | {'int': 3122} |
| `websockifyPssKb` | {'int': 3122} |
| `windowRouterPssKb` | {'int': 3122} |
| `x11vncPssKb` | {'int': 3122} |
| `xfcePanelPssKb` | {'int': 3122} |
| `xfwm4PssKb` | {'int': 3122} |
| `xvfbPssKb` | {'int': 3122} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 633} |
| `kind` | {'str': 633} |
| `source` | {'str': 633} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3122 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
