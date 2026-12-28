# sandbox_telemetry_parse — 2026-12-29 00:24:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=684184 lines=983
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 441 |
| `process_role_sample` | 441 |
| `store_fuse_start` | 93 |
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
| `chromeBrowserPssKb` | {'int': 441} |
| `chromeGpuPssKb` | {'int': 441} |
| `chromeOtherPssKb` | {'int': 441} |
| `chromeProcesses` | {'int': 441} |
| `chromeProfiles` | {'int': 441} |
| `chromeRendererMaxPssKb` | {'int': 441} |
| `chromeRendererPssKb` | {'int': 441} |
| `chromeRenderers` | {'int': 441} |
| `chromeTabs` | {'int': 441} |
| `chromeTabsProbedProfiles` | {'int': 441} |
| `chromeUtilityPssKb` | {'int': 441} |
| `desktopPssKb` | {'int': 441} |
| `hostPssKb` | {'int': 441} |
| `initMode` | {'str': 441} |
| `kind` | {'str': 441} |
| `memAvailableKb` | {'int': 441} |
| `memTotalKb` | {'int': 441} |
| `memoryTuning` | {'bool': 441} |
| `otherPssKb` | {'int': 441} |
| `processes` | {'int': 441} |
| `pssFallbackProcesses` | {'int': 441} |
| `pssShmemKb` | {'int': 441} |
| `shmemKb` | {'int': 441} |
| `systemdProcesses` | {'int': 441} |
| `systemdPssKb` | {'int': 441} |
| `tmpfsDevShmKb` | {'int': 441} |
| `tmpfsOtherKb` | {'int': 441} |
| `tmpfsRunKb` | {'int': 441} |
| `tmpfsRunUserKb` | {'int': 441} |
| `tmpfsTailnetKb` | {'int': 441} |
| `tmpfsTotalUsedKb` | {'int': 441} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 441} |
| `boundedLogPssKb` | {'int': 441} |
| `boxNodeOtherPssKb` | {'int': 441} |
| `boxSystemPssKb` | {'int': 441} |
| `cookiePersistPssKb` | {'int': 441} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 441} |
| `desktopOtherPssKb` | {'int': 441} |
| `egressTunnelPssKb` | {'int': 441} |
| `execDaemonPrimaryPssKb` | {'int': 441} |
| `execDaemonWindowProcesses` | {'int': 441} |
| `execDaemonWindowPssKb` | {'int': 441} |
| `exitWatchPssKb` | {'int': 441} |
| `kind` | {'str': 441} |
| `memoryTuning` | {'bool': 441} |
| `memoryWatchPssKb` | {'int': 441} |
| `picomPssKb` | {'int': 441} |
| `playwrightServerPssKb` | {'int': 441} |
| `playwrightWorkerPssKb` | {'int': 441} |
| `sandHostPssKb` | {'int': 441} |
| `sessionSyncPssKb` | {'int': 441} |
| `storeFusePssKb` | {'int': 441} |
| `supervisorPssKb` | {'int': 441} |
| `systemdJournaldPssKb` | {'int': 441} |
| `systemdOtherPssKb` | {'int': 441} |
| `trustAnchorsPssKb` | {'int': 441} |
| `uaGovernorPssKb` | {'int': 441} |
| `unrecognizedNodeProcesses` | {'int': 441} |
| `unrecognizedNodePssKb` | {'int': 441} |
| `unrecognizedOtherPssKb` | {'int': 441} |
| `webBotAuthPssKb` | {'int': 441} |
| `websockifyPssKb` | {'int': 441} |
| `windowRouterPssKb` | {'int': 441} |
| `x11vncPssKb` | {'int': 441} |
| `xfcePanelPssKb` | {'int': 441} |
| `xfwm4PssKb` | {'int': 441} |
| `xvfbPssKb` | {'int': 441} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 93} |
| `kind` | {'str': 93} |
| `source` | {'str': 93} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=441 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
