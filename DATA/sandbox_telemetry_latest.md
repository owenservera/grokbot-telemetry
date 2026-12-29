# sandbox_telemetry_parse — 2026-12-29 02:36:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=834412 lines=1193
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 538 |
| `process_role_sample` | 538 |
| `store_fuse_start` | 109 |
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
| `chromeBrowserPssKb` | {'int': 538} |
| `chromeGpuPssKb` | {'int': 538} |
| `chromeOtherPssKb` | {'int': 538} |
| `chromeProcesses` | {'int': 538} |
| `chromeProfiles` | {'int': 538} |
| `chromeRendererMaxPssKb` | {'int': 538} |
| `chromeRendererPssKb` | {'int': 538} |
| `chromeRenderers` | {'int': 538} |
| `chromeTabs` | {'int': 538} |
| `chromeTabsProbedProfiles` | {'int': 538} |
| `chromeUtilityPssKb` | {'int': 538} |
| `desktopPssKb` | {'int': 538} |
| `hostPssKb` | {'int': 538} |
| `initMode` | {'str': 538} |
| `kind` | {'str': 538} |
| `memAvailableKb` | {'int': 538} |
| `memTotalKb` | {'int': 538} |
| `memoryTuning` | {'bool': 538} |
| `otherPssKb` | {'int': 538} |
| `processes` | {'int': 538} |
| `pssFallbackProcesses` | {'int': 538} |
| `pssShmemKb` | {'int': 538} |
| `shmemKb` | {'int': 538} |
| `systemdProcesses` | {'int': 538} |
| `systemdPssKb` | {'int': 538} |
| `tmpfsDevShmKb` | {'int': 538} |
| `tmpfsOtherKb` | {'int': 538} |
| `tmpfsRunKb` | {'int': 538} |
| `tmpfsRunUserKb` | {'int': 538} |
| `tmpfsTailnetKb` | {'int': 538} |
| `tmpfsTotalUsedKb` | {'int': 538} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 538} |
| `boundedLogPssKb` | {'int': 538} |
| `boxNodeOtherPssKb` | {'int': 538} |
| `boxSystemPssKb` | {'int': 538} |
| `cookiePersistPssKb` | {'int': 538} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 538} |
| `desktopOtherPssKb` | {'int': 538} |
| `egressTunnelPssKb` | {'int': 538} |
| `execDaemonPrimaryPssKb` | {'int': 538} |
| `execDaemonWindowProcesses` | {'int': 538} |
| `execDaemonWindowPssKb` | {'int': 538} |
| `exitWatchPssKb` | {'int': 538} |
| `kind` | {'str': 538} |
| `memoryTuning` | {'bool': 538} |
| `memoryWatchPssKb` | {'int': 538} |
| `picomPssKb` | {'int': 538} |
| `playwrightServerPssKb` | {'int': 538} |
| `playwrightWorkerPssKb` | {'int': 538} |
| `sandHostPssKb` | {'int': 538} |
| `sessionSyncPssKb` | {'int': 538} |
| `storeFusePssKb` | {'int': 538} |
| `supervisorPssKb` | {'int': 538} |
| `systemdJournaldPssKb` | {'int': 538} |
| `systemdOtherPssKb` | {'int': 538} |
| `trustAnchorsPssKb` | {'int': 538} |
| `uaGovernorPssKb` | {'int': 538} |
| `unrecognizedNodeProcesses` | {'int': 538} |
| `unrecognizedNodePssKb` | {'int': 538} |
| `unrecognizedOtherPssKb` | {'int': 538} |
| `webBotAuthPssKb` | {'int': 538} |
| `websockifyPssKb` | {'int': 538} |
| `windowRouterPssKb` | {'int': 538} |
| `x11vncPssKb` | {'int': 538} |
| `xfcePanelPssKb` | {'int': 538} |
| `xfwm4PssKb` | {'int': 538} |
| `xvfbPssKb` | {'int': 538} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 109} |
| `kind` | {'str': 109} |
| `source` | {'str': 109} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=538 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
