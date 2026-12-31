# sandbox_telemetry_parse — 2026-12-31 14:04:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4751327 lines=6764
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3066 |
| `process_role_sample` | 3066 |
| `store_fuse_start` | 620 |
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
| `chromeBrowserPssKb` | {'int': 3066} |
| `chromeGpuPssKb` | {'int': 3066} |
| `chromeOtherPssKb` | {'int': 3066} |
| `chromeProcesses` | {'int': 3066} |
| `chromeProfiles` | {'int': 3066} |
| `chromeRendererMaxPssKb` | {'int': 3066} |
| `chromeRendererPssKb` | {'int': 3066} |
| `chromeRenderers` | {'int': 3066} |
| `chromeTabs` | {'int': 3066} |
| `chromeTabsProbedProfiles` | {'int': 3066} |
| `chromeUtilityPssKb` | {'int': 3066} |
| `desktopPssKb` | {'int': 3066} |
| `hostPssKb` | {'int': 3066} |
| `initMode` | {'str': 3066} |
| `kind` | {'str': 3066} |
| `memAvailableKb` | {'int': 3066} |
| `memTotalKb` | {'int': 3066} |
| `memoryTuning` | {'bool': 3066} |
| `otherPssKb` | {'int': 3066} |
| `processes` | {'int': 3066} |
| `pssFallbackProcesses` | {'int': 3066} |
| `pssShmemKb` | {'int': 3066} |
| `shmemKb` | {'int': 3066} |
| `systemdProcesses` | {'int': 3066} |
| `systemdPssKb` | {'int': 3066} |
| `tmpfsDevShmKb` | {'int': 3066} |
| `tmpfsOtherKb` | {'int': 3066} |
| `tmpfsRunKb` | {'int': 3066} |
| `tmpfsRunUserKb` | {'int': 3066} |
| `tmpfsTailnetKb` | {'int': 3066} |
| `tmpfsTotalUsedKb` | {'int': 3066} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3066} |
| `boundedLogPssKb` | {'int': 3066} |
| `boxNodeOtherPssKb` | {'int': 3066} |
| `boxSystemPssKb` | {'int': 3066} |
| `cookiePersistPssKb` | {'int': 3066} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3066} |
| `desktopOtherPssKb` | {'int': 3066} |
| `egressTunnelPssKb` | {'int': 3066} |
| `execDaemonPrimaryPssKb` | {'int': 3066} |
| `execDaemonWindowProcesses` | {'int': 3066} |
| `execDaemonWindowPssKb` | {'int': 3066} |
| `exitWatchPssKb` | {'int': 3066} |
| `kind` | {'str': 3066} |
| `memoryTuning` | {'bool': 3066} |
| `memoryWatchPssKb` | {'int': 3066} |
| `picomPssKb` | {'int': 3066} |
| `playwrightServerPssKb` | {'int': 3066} |
| `playwrightWorkerPssKb` | {'int': 3066} |
| `sandHostPssKb` | {'int': 3066} |
| `sessionSyncPssKb` | {'int': 3066} |
| `storeFusePssKb` | {'int': 3066} |
| `supervisorPssKb` | {'int': 3066} |
| `systemdJournaldPssKb` | {'int': 3066} |
| `systemdOtherPssKb` | {'int': 3066} |
| `trustAnchorsPssKb` | {'int': 3066} |
| `uaGovernorPssKb` | {'int': 3066} |
| `unrecognizedNodeProcesses` | {'int': 3066} |
| `unrecognizedNodePssKb` | {'int': 3066} |
| `unrecognizedOtherPssKb` | {'int': 3066} |
| `webBotAuthPssKb` | {'int': 3066} |
| `websockifyPssKb` | {'int': 3066} |
| `windowRouterPssKb` | {'int': 3066} |
| `x11vncPssKb` | {'int': 3066} |
| `xfcePanelPssKb` | {'int': 3066} |
| `xfwm4PssKb` | {'int': 3066} |
| `xvfbPssKb` | {'int': 3066} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 620} |
| `kind` | {'str': 620} |
| `source` | {'str': 620} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3066 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
