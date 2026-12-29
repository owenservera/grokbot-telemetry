# sandbox_telemetry_parse — 2026-12-29 01:25:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=759959 lines=1087
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 490 |
| `process_role_sample` | 490 |
| `store_fuse_start` | 99 |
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
| `chromeBrowserPssKb` | {'int': 490} |
| `chromeGpuPssKb` | {'int': 490} |
| `chromeOtherPssKb` | {'int': 490} |
| `chromeProcesses` | {'int': 490} |
| `chromeProfiles` | {'int': 490} |
| `chromeRendererMaxPssKb` | {'int': 490} |
| `chromeRendererPssKb` | {'int': 490} |
| `chromeRenderers` | {'int': 490} |
| `chromeTabs` | {'int': 490} |
| `chromeTabsProbedProfiles` | {'int': 490} |
| `chromeUtilityPssKb` | {'int': 490} |
| `desktopPssKb` | {'int': 490} |
| `hostPssKb` | {'int': 490} |
| `initMode` | {'str': 490} |
| `kind` | {'str': 490} |
| `memAvailableKb` | {'int': 490} |
| `memTotalKb` | {'int': 490} |
| `memoryTuning` | {'bool': 490} |
| `otherPssKb` | {'int': 490} |
| `processes` | {'int': 490} |
| `pssFallbackProcesses` | {'int': 490} |
| `pssShmemKb` | {'int': 490} |
| `shmemKb` | {'int': 490} |
| `systemdProcesses` | {'int': 490} |
| `systemdPssKb` | {'int': 490} |
| `tmpfsDevShmKb` | {'int': 490} |
| `tmpfsOtherKb` | {'int': 490} |
| `tmpfsRunKb` | {'int': 490} |
| `tmpfsRunUserKb` | {'int': 490} |
| `tmpfsTailnetKb` | {'int': 490} |
| `tmpfsTotalUsedKb` | {'int': 490} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 490} |
| `boundedLogPssKb` | {'int': 490} |
| `boxNodeOtherPssKb` | {'int': 490} |
| `boxSystemPssKb` | {'int': 490} |
| `cookiePersistPssKb` | {'int': 490} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 490} |
| `desktopOtherPssKb` | {'int': 490} |
| `egressTunnelPssKb` | {'int': 490} |
| `execDaemonPrimaryPssKb` | {'int': 490} |
| `execDaemonWindowProcesses` | {'int': 490} |
| `execDaemonWindowPssKb` | {'int': 490} |
| `exitWatchPssKb` | {'int': 490} |
| `kind` | {'str': 490} |
| `memoryTuning` | {'bool': 490} |
| `memoryWatchPssKb` | {'int': 490} |
| `picomPssKb` | {'int': 490} |
| `playwrightServerPssKb` | {'int': 490} |
| `playwrightWorkerPssKb` | {'int': 490} |
| `sandHostPssKb` | {'int': 490} |
| `sessionSyncPssKb` | {'int': 490} |
| `storeFusePssKb` | {'int': 490} |
| `supervisorPssKb` | {'int': 490} |
| `systemdJournaldPssKb` | {'int': 490} |
| `systemdOtherPssKb` | {'int': 490} |
| `trustAnchorsPssKb` | {'int': 490} |
| `uaGovernorPssKb` | {'int': 490} |
| `unrecognizedNodeProcesses` | {'int': 490} |
| `unrecognizedNodePssKb` | {'int': 490} |
| `unrecognizedOtherPssKb` | {'int': 490} |
| `webBotAuthPssKb` | {'int': 490} |
| `websockifyPssKb` | {'int': 490} |
| `windowRouterPssKb` | {'int': 490} |
| `x11vncPssKb` | {'int': 490} |
| `xfcePanelPssKb` | {'int': 490} |
| `xfwm4PssKb` | {'int': 490} |
| `xvfbPssKb` | {'int': 490} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 99} |
| `kind` | {'str': 99} |
| `source` | {'str': 99} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=490 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
