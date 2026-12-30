# sandbox_telemetry_parse — 2026-12-30 15:24:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3279591 lines=4656
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2117 |
| `process_role_sample` | 2117 |
| `store_fuse_start` | 414 |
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
| `chromeBrowserPssKb` | {'int': 2117} |
| `chromeGpuPssKb` | {'int': 2117} |
| `chromeOtherPssKb` | {'int': 2117} |
| `chromeProcesses` | {'int': 2117} |
| `chromeProfiles` | {'int': 2117} |
| `chromeRendererMaxPssKb` | {'int': 2117} |
| `chromeRendererPssKb` | {'int': 2117} |
| `chromeRenderers` | {'int': 2117} |
| `chromeTabs` | {'int': 2117} |
| `chromeTabsProbedProfiles` | {'int': 2117} |
| `chromeUtilityPssKb` | {'int': 2117} |
| `desktopPssKb` | {'int': 2117} |
| `hostPssKb` | {'int': 2117} |
| `initMode` | {'str': 2117} |
| `kind` | {'str': 2117} |
| `memAvailableKb` | {'int': 2117} |
| `memTotalKb` | {'int': 2117} |
| `memoryTuning` | {'bool': 2117} |
| `otherPssKb` | {'int': 2117} |
| `processes` | {'int': 2117} |
| `pssFallbackProcesses` | {'int': 2117} |
| `pssShmemKb` | {'int': 2117} |
| `shmemKb` | {'int': 2117} |
| `systemdProcesses` | {'int': 2117} |
| `systemdPssKb` | {'int': 2117} |
| `tmpfsDevShmKb` | {'int': 2117} |
| `tmpfsOtherKb` | {'int': 2117} |
| `tmpfsRunKb` | {'int': 2117} |
| `tmpfsRunUserKb` | {'int': 2117} |
| `tmpfsTailnetKb` | {'int': 2117} |
| `tmpfsTotalUsedKb` | {'int': 2117} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2117} |
| `boundedLogPssKb` | {'int': 2117} |
| `boxNodeOtherPssKb` | {'int': 2117} |
| `boxSystemPssKb` | {'int': 2117} |
| `cookiePersistPssKb` | {'int': 2117} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2117} |
| `desktopOtherPssKb` | {'int': 2117} |
| `egressTunnelPssKb` | {'int': 2117} |
| `execDaemonPrimaryPssKb` | {'int': 2117} |
| `execDaemonWindowProcesses` | {'int': 2117} |
| `execDaemonWindowPssKb` | {'int': 2117} |
| `exitWatchPssKb` | {'int': 2117} |
| `kind` | {'str': 2117} |
| `memoryTuning` | {'bool': 2117} |
| `memoryWatchPssKb` | {'int': 2117} |
| `picomPssKb` | {'int': 2117} |
| `playwrightServerPssKb` | {'int': 2117} |
| `playwrightWorkerPssKb` | {'int': 2117} |
| `sandHostPssKb` | {'int': 2117} |
| `sessionSyncPssKb` | {'int': 2117} |
| `storeFusePssKb` | {'int': 2117} |
| `supervisorPssKb` | {'int': 2117} |
| `systemdJournaldPssKb` | {'int': 2117} |
| `systemdOtherPssKb` | {'int': 2117} |
| `trustAnchorsPssKb` | {'int': 2117} |
| `uaGovernorPssKb` | {'int': 2117} |
| `unrecognizedNodeProcesses` | {'int': 2117} |
| `unrecognizedNodePssKb` | {'int': 2117} |
| `unrecognizedOtherPssKb` | {'int': 2117} |
| `webBotAuthPssKb` | {'int': 2117} |
| `websockifyPssKb` | {'int': 2117} |
| `windowRouterPssKb` | {'int': 2117} |
| `x11vncPssKb` | {'int': 2117} |
| `xfcePanelPssKb` | {'int': 2117} |
| `xfwm4PssKb` | {'int': 2117} |
| `xvfbPssKb` | {'int': 2117} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 414} |
| `kind` | {'str': 414} |
| `source` | {'str': 414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2117 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
