# sandbox_telemetry_parse — 2026-12-31 23:48:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5364667 lines=7653
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3461 |
| `process_role_sample` | 3461 |
| `store_fuse_start` | 719 |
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
| `chromeBrowserPssKb` | {'int': 3461} |
| `chromeGpuPssKb` | {'int': 3461} |
| `chromeOtherPssKb` | {'int': 3461} |
| `chromeProcesses` | {'int': 3461} |
| `chromeProfiles` | {'int': 3461} |
| `chromeRendererMaxPssKb` | {'int': 3461} |
| `chromeRendererPssKb` | {'int': 3461} |
| `chromeRenderers` | {'int': 3461} |
| `chromeTabs` | {'int': 3461} |
| `chromeTabsProbedProfiles` | {'int': 3461} |
| `chromeUtilityPssKb` | {'int': 3461} |
| `desktopPssKb` | {'int': 3461} |
| `hostPssKb` | {'int': 3461} |
| `initMode` | {'str': 3461} |
| `kind` | {'str': 3461} |
| `memAvailableKb` | {'int': 3461} |
| `memTotalKb` | {'int': 3461} |
| `memoryTuning` | {'bool': 3461} |
| `otherPssKb` | {'int': 3461} |
| `processes` | {'int': 3461} |
| `pssFallbackProcesses` | {'int': 3461} |
| `pssShmemKb` | {'int': 3461} |
| `shmemKb` | {'int': 3461} |
| `systemdProcesses` | {'int': 3461} |
| `systemdPssKb` | {'int': 3461} |
| `tmpfsDevShmKb` | {'int': 3461} |
| `tmpfsOtherKb` | {'int': 3461} |
| `tmpfsRunKb` | {'int': 3461} |
| `tmpfsRunUserKb` | {'int': 3461} |
| `tmpfsTailnetKb` | {'int': 3461} |
| `tmpfsTotalUsedKb` | {'int': 3461} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3461} |
| `boundedLogPssKb` | {'int': 3461} |
| `boxNodeOtherPssKb` | {'int': 3461} |
| `boxSystemPssKb` | {'int': 3461} |
| `cookiePersistPssKb` | {'int': 3461} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3461} |
| `desktopOtherPssKb` | {'int': 3461} |
| `egressTunnelPssKb` | {'int': 3461} |
| `execDaemonPrimaryPssKb` | {'int': 3461} |
| `execDaemonWindowProcesses` | {'int': 3461} |
| `execDaemonWindowPssKb` | {'int': 3461} |
| `exitWatchPssKb` | {'int': 3461} |
| `kind` | {'str': 3461} |
| `memoryTuning` | {'bool': 3461} |
| `memoryWatchPssKb` | {'int': 3461} |
| `picomPssKb` | {'int': 3461} |
| `playwrightServerPssKb` | {'int': 3461} |
| `playwrightWorkerPssKb` | {'int': 3461} |
| `sandHostPssKb` | {'int': 3461} |
| `sessionSyncPssKb` | {'int': 3461} |
| `storeFusePssKb` | {'int': 3461} |
| `supervisorPssKb` | {'int': 3461} |
| `systemdJournaldPssKb` | {'int': 3461} |
| `systemdOtherPssKb` | {'int': 3461} |
| `trustAnchorsPssKb` | {'int': 3461} |
| `uaGovernorPssKb` | {'int': 3461} |
| `unrecognizedNodeProcesses` | {'int': 3461} |
| `unrecognizedNodePssKb` | {'int': 3461} |
| `unrecognizedOtherPssKb` | {'int': 3461} |
| `webBotAuthPssKb` | {'int': 3461} |
| `websockifyPssKb` | {'int': 3461} |
| `windowRouterPssKb` | {'int': 3461} |
| `x11vncPssKb` | {'int': 3461} |
| `xfcePanelPssKb` | {'int': 3461} |
| `xfwm4PssKb` | {'int': 3461} |
| `xvfbPssKb` | {'int': 3461} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 719} |
| `kind` | {'str': 719} |
| `source` | {'str': 719} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3461 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
