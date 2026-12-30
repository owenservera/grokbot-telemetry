# sandbox_telemetry_parse — 2026-12-30 20:11:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3591104 lines=5101
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2318 |
| `process_role_sample` | 2318 |
| `store_fuse_start` | 457 |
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
| `chromeBrowserPssKb` | {'int': 2318} |
| `chromeGpuPssKb` | {'int': 2318} |
| `chromeOtherPssKb` | {'int': 2318} |
| `chromeProcesses` | {'int': 2318} |
| `chromeProfiles` | {'int': 2318} |
| `chromeRendererMaxPssKb` | {'int': 2318} |
| `chromeRendererPssKb` | {'int': 2318} |
| `chromeRenderers` | {'int': 2318} |
| `chromeTabs` | {'int': 2318} |
| `chromeTabsProbedProfiles` | {'int': 2318} |
| `chromeUtilityPssKb` | {'int': 2318} |
| `desktopPssKb` | {'int': 2318} |
| `hostPssKb` | {'int': 2318} |
| `initMode` | {'str': 2318} |
| `kind` | {'str': 2318} |
| `memAvailableKb` | {'int': 2318} |
| `memTotalKb` | {'int': 2318} |
| `memoryTuning` | {'bool': 2318} |
| `otherPssKb` | {'int': 2318} |
| `processes` | {'int': 2318} |
| `pssFallbackProcesses` | {'int': 2318} |
| `pssShmemKb` | {'int': 2318} |
| `shmemKb` | {'int': 2318} |
| `systemdProcesses` | {'int': 2318} |
| `systemdPssKb` | {'int': 2318} |
| `tmpfsDevShmKb` | {'int': 2318} |
| `tmpfsOtherKb` | {'int': 2318} |
| `tmpfsRunKb` | {'int': 2318} |
| `tmpfsRunUserKb` | {'int': 2318} |
| `tmpfsTailnetKb` | {'int': 2318} |
| `tmpfsTotalUsedKb` | {'int': 2318} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2318} |
| `boundedLogPssKb` | {'int': 2318} |
| `boxNodeOtherPssKb` | {'int': 2318} |
| `boxSystemPssKb` | {'int': 2318} |
| `cookiePersistPssKb` | {'int': 2318} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2318} |
| `desktopOtherPssKb` | {'int': 2318} |
| `egressTunnelPssKb` | {'int': 2318} |
| `execDaemonPrimaryPssKb` | {'int': 2318} |
| `execDaemonWindowProcesses` | {'int': 2318} |
| `execDaemonWindowPssKb` | {'int': 2318} |
| `exitWatchPssKb` | {'int': 2318} |
| `kind` | {'str': 2318} |
| `memoryTuning` | {'bool': 2318} |
| `memoryWatchPssKb` | {'int': 2318} |
| `picomPssKb` | {'int': 2318} |
| `playwrightServerPssKb` | {'int': 2318} |
| `playwrightWorkerPssKb` | {'int': 2318} |
| `sandHostPssKb` | {'int': 2318} |
| `sessionSyncPssKb` | {'int': 2318} |
| `storeFusePssKb` | {'int': 2318} |
| `supervisorPssKb` | {'int': 2318} |
| `systemdJournaldPssKb` | {'int': 2318} |
| `systemdOtherPssKb` | {'int': 2318} |
| `trustAnchorsPssKb` | {'int': 2318} |
| `uaGovernorPssKb` | {'int': 2318} |
| `unrecognizedNodeProcesses` | {'int': 2318} |
| `unrecognizedNodePssKb` | {'int': 2318} |
| `unrecognizedOtherPssKb` | {'int': 2318} |
| `webBotAuthPssKb` | {'int': 2318} |
| `websockifyPssKb` | {'int': 2318} |
| `windowRouterPssKb` | {'int': 2318} |
| `x11vncPssKb` | {'int': 2318} |
| `xfcePanelPssKb` | {'int': 2318} |
| `xfwm4PssKb` | {'int': 2318} |
| `xvfbPssKb` | {'int': 2318} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 457} |
| `kind` | {'str': 457} |
| `source` | {'str': 457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2318 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
