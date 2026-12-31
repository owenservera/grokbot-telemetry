# sandbox_telemetry_parse — 2026-12-31 20:28:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5149116 lines=7344
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3322 |
| `process_role_sample` | 3322 |
| `store_fuse_start` | 688 |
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
| `chromeBrowserPssKb` | {'int': 3322} |
| `chromeGpuPssKb` | {'int': 3322} |
| `chromeOtherPssKb` | {'int': 3322} |
| `chromeProcesses` | {'int': 3322} |
| `chromeProfiles` | {'int': 3322} |
| `chromeRendererMaxPssKb` | {'int': 3322} |
| `chromeRendererPssKb` | {'int': 3322} |
| `chromeRenderers` | {'int': 3322} |
| `chromeTabs` | {'int': 3322} |
| `chromeTabsProbedProfiles` | {'int': 3322} |
| `chromeUtilityPssKb` | {'int': 3322} |
| `desktopPssKb` | {'int': 3322} |
| `hostPssKb` | {'int': 3322} |
| `initMode` | {'str': 3322} |
| `kind` | {'str': 3322} |
| `memAvailableKb` | {'int': 3322} |
| `memTotalKb` | {'int': 3322} |
| `memoryTuning` | {'bool': 3322} |
| `otherPssKb` | {'int': 3322} |
| `processes` | {'int': 3322} |
| `pssFallbackProcesses` | {'int': 3322} |
| `pssShmemKb` | {'int': 3322} |
| `shmemKb` | {'int': 3322} |
| `systemdProcesses` | {'int': 3322} |
| `systemdPssKb` | {'int': 3322} |
| `tmpfsDevShmKb` | {'int': 3322} |
| `tmpfsOtherKb` | {'int': 3322} |
| `tmpfsRunKb` | {'int': 3322} |
| `tmpfsRunUserKb` | {'int': 3322} |
| `tmpfsTailnetKb` | {'int': 3322} |
| `tmpfsTotalUsedKb` | {'int': 3322} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3322} |
| `boundedLogPssKb` | {'int': 3322} |
| `boxNodeOtherPssKb` | {'int': 3322} |
| `boxSystemPssKb` | {'int': 3322} |
| `cookiePersistPssKb` | {'int': 3322} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3322} |
| `desktopOtherPssKb` | {'int': 3322} |
| `egressTunnelPssKb` | {'int': 3322} |
| `execDaemonPrimaryPssKb` | {'int': 3322} |
| `execDaemonWindowProcesses` | {'int': 3322} |
| `execDaemonWindowPssKb` | {'int': 3322} |
| `exitWatchPssKb` | {'int': 3322} |
| `kind` | {'str': 3322} |
| `memoryTuning` | {'bool': 3322} |
| `memoryWatchPssKb` | {'int': 3322} |
| `picomPssKb` | {'int': 3322} |
| `playwrightServerPssKb` | {'int': 3322} |
| `playwrightWorkerPssKb` | {'int': 3322} |
| `sandHostPssKb` | {'int': 3322} |
| `sessionSyncPssKb` | {'int': 3322} |
| `storeFusePssKb` | {'int': 3322} |
| `supervisorPssKb` | {'int': 3322} |
| `systemdJournaldPssKb` | {'int': 3322} |
| `systemdOtherPssKb` | {'int': 3322} |
| `trustAnchorsPssKb` | {'int': 3322} |
| `uaGovernorPssKb` | {'int': 3322} |
| `unrecognizedNodeProcesses` | {'int': 3322} |
| `unrecognizedNodePssKb` | {'int': 3322} |
| `unrecognizedOtherPssKb` | {'int': 3322} |
| `webBotAuthPssKb` | {'int': 3322} |
| `websockifyPssKb` | {'int': 3322} |
| `windowRouterPssKb` | {'int': 3322} |
| `x11vncPssKb` | {'int': 3322} |
| `xfcePanelPssKb` | {'int': 3322} |
| `xfwm4PssKb` | {'int': 3322} |
| `xvfbPssKb` | {'int': 3322} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 688} |
| `kind` | {'str': 688} |
| `source` | {'str': 688} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3322 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
