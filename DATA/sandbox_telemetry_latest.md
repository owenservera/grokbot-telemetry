# sandbox_telemetry_parse — 2026-12-29 16:21:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1737501 lines=2479
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1121 |
| `process_role_sample` | 1121 |
| `store_fuse_start` | 229 |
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
| `chromeBrowserPssKb` | {'int': 1121} |
| `chromeGpuPssKb` | {'int': 1121} |
| `chromeOtherPssKb` | {'int': 1121} |
| `chromeProcesses` | {'int': 1121} |
| `chromeProfiles` | {'int': 1121} |
| `chromeRendererMaxPssKb` | {'int': 1121} |
| `chromeRendererPssKb` | {'int': 1121} |
| `chromeRenderers` | {'int': 1121} |
| `chromeTabs` | {'int': 1121} |
| `chromeTabsProbedProfiles` | {'int': 1121} |
| `chromeUtilityPssKb` | {'int': 1121} |
| `desktopPssKb` | {'int': 1121} |
| `hostPssKb` | {'int': 1121} |
| `initMode` | {'str': 1121} |
| `kind` | {'str': 1121} |
| `memAvailableKb` | {'int': 1121} |
| `memTotalKb` | {'int': 1121} |
| `memoryTuning` | {'bool': 1121} |
| `otherPssKb` | {'int': 1121} |
| `processes` | {'int': 1121} |
| `pssFallbackProcesses` | {'int': 1121} |
| `pssShmemKb` | {'int': 1121} |
| `shmemKb` | {'int': 1121} |
| `systemdProcesses` | {'int': 1121} |
| `systemdPssKb` | {'int': 1121} |
| `tmpfsDevShmKb` | {'int': 1121} |
| `tmpfsOtherKb` | {'int': 1121} |
| `tmpfsRunKb` | {'int': 1121} |
| `tmpfsRunUserKb` | {'int': 1121} |
| `tmpfsTailnetKb` | {'int': 1121} |
| `tmpfsTotalUsedKb` | {'int': 1121} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1121} |
| `boundedLogPssKb` | {'int': 1121} |
| `boxNodeOtherPssKb` | {'int': 1121} |
| `boxSystemPssKb` | {'int': 1121} |
| `cookiePersistPssKb` | {'int': 1121} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1121} |
| `desktopOtherPssKb` | {'int': 1121} |
| `egressTunnelPssKb` | {'int': 1121} |
| `execDaemonPrimaryPssKb` | {'int': 1121} |
| `execDaemonWindowProcesses` | {'int': 1121} |
| `execDaemonWindowPssKb` | {'int': 1121} |
| `exitWatchPssKb` | {'int': 1121} |
| `kind` | {'str': 1121} |
| `memoryTuning` | {'bool': 1121} |
| `memoryWatchPssKb` | {'int': 1121} |
| `picomPssKb` | {'int': 1121} |
| `playwrightServerPssKb` | {'int': 1121} |
| `playwrightWorkerPssKb` | {'int': 1121} |
| `sandHostPssKb` | {'int': 1121} |
| `sessionSyncPssKb` | {'int': 1121} |
| `storeFusePssKb` | {'int': 1121} |
| `supervisorPssKb` | {'int': 1121} |
| `systemdJournaldPssKb` | {'int': 1121} |
| `systemdOtherPssKb` | {'int': 1121} |
| `trustAnchorsPssKb` | {'int': 1121} |
| `uaGovernorPssKb` | {'int': 1121} |
| `unrecognizedNodeProcesses` | {'int': 1121} |
| `unrecognizedNodePssKb` | {'int': 1121} |
| `unrecognizedOtherPssKb` | {'int': 1121} |
| `webBotAuthPssKb` | {'int': 1121} |
| `websockifyPssKb` | {'int': 1121} |
| `windowRouterPssKb` | {'int': 1121} |
| `x11vncPssKb` | {'int': 1121} |
| `xfcePanelPssKb` | {'int': 1121} |
| `xfwm4PssKb` | {'int': 1121} |
| `xvfbPssKb` | {'int': 1121} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 229} |
| `kind` | {'str': 229} |
| `source` | {'str': 229} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1121 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
