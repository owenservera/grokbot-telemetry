# sandbox_telemetry_parse — 2026-12-28 23:26:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=623593 lines=895
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 402 |
| `process_role_sample` | 402 |
| `store_fuse_start` | 83 |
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
| `chromeBrowserPssKb` | {'int': 402} |
| `chromeGpuPssKb` | {'int': 402} |
| `chromeOtherPssKb` | {'int': 402} |
| `chromeProcesses` | {'int': 402} |
| `chromeProfiles` | {'int': 402} |
| `chromeRendererMaxPssKb` | {'int': 402} |
| `chromeRendererPssKb` | {'int': 402} |
| `chromeRenderers` | {'int': 402} |
| `chromeTabs` | {'int': 402} |
| `chromeTabsProbedProfiles` | {'int': 402} |
| `chromeUtilityPssKb` | {'int': 402} |
| `desktopPssKb` | {'int': 402} |
| `hostPssKb` | {'int': 402} |
| `initMode` | {'str': 402} |
| `kind` | {'str': 402} |
| `memAvailableKb` | {'int': 402} |
| `memTotalKb` | {'int': 402} |
| `memoryTuning` | {'bool': 402} |
| `otherPssKb` | {'int': 402} |
| `processes` | {'int': 402} |
| `pssFallbackProcesses` | {'int': 402} |
| `pssShmemKb` | {'int': 402} |
| `shmemKb` | {'int': 402} |
| `systemdProcesses` | {'int': 402} |
| `systemdPssKb` | {'int': 402} |
| `tmpfsDevShmKb` | {'int': 402} |
| `tmpfsOtherKb` | {'int': 402} |
| `tmpfsRunKb` | {'int': 402} |
| `tmpfsRunUserKb` | {'int': 402} |
| `tmpfsTailnetKb` | {'int': 402} |
| `tmpfsTotalUsedKb` | {'int': 402} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 402} |
| `boundedLogPssKb` | {'int': 402} |
| `boxNodeOtherPssKb` | {'int': 402} |
| `boxSystemPssKb` | {'int': 402} |
| `cookiePersistPssKb` | {'int': 402} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 402} |
| `desktopOtherPssKb` | {'int': 402} |
| `egressTunnelPssKb` | {'int': 402} |
| `execDaemonPrimaryPssKb` | {'int': 402} |
| `execDaemonWindowProcesses` | {'int': 402} |
| `execDaemonWindowPssKb` | {'int': 402} |
| `exitWatchPssKb` | {'int': 402} |
| `kind` | {'str': 402} |
| `memoryTuning` | {'bool': 402} |
| `memoryWatchPssKb` | {'int': 402} |
| `picomPssKb` | {'int': 402} |
| `playwrightServerPssKb` | {'int': 402} |
| `playwrightWorkerPssKb` | {'int': 402} |
| `sandHostPssKb` | {'int': 402} |
| `sessionSyncPssKb` | {'int': 402} |
| `storeFusePssKb` | {'int': 402} |
| `supervisorPssKb` | {'int': 402} |
| `systemdJournaldPssKb` | {'int': 402} |
| `systemdOtherPssKb` | {'int': 402} |
| `trustAnchorsPssKb` | {'int': 402} |
| `uaGovernorPssKb` | {'int': 402} |
| `unrecognizedNodeProcesses` | {'int': 402} |
| `unrecognizedNodePssKb` | {'int': 402} |
| `unrecognizedOtherPssKb` | {'int': 402} |
| `webBotAuthPssKb` | {'int': 402} |
| `websockifyPssKb` | {'int': 402} |
| `windowRouterPssKb` | {'int': 402} |
| `x11vncPssKb` | {'int': 402} |
| `xfcePanelPssKb` | {'int': 402} |
| `xfwm4PssKb` | {'int': 402} |
| `xvfbPssKb` | {'int': 402} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 83} |
| `kind` | {'str': 83} |
| `source` | {'str': 83} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=402 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
