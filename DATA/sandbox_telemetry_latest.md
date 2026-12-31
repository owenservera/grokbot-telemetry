# sandbox_telemetry_parse — 2026-12-31 08:07:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4361999 lines=6206
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2815 |
| `process_role_sample` | 2815 |
| `store_fuse_start` | 564 |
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
| `chromeBrowserPssKb` | {'int': 2815} |
| `chromeGpuPssKb` | {'int': 2815} |
| `chromeOtherPssKb` | {'int': 2815} |
| `chromeProcesses` | {'int': 2815} |
| `chromeProfiles` | {'int': 2815} |
| `chromeRendererMaxPssKb` | {'int': 2815} |
| `chromeRendererPssKb` | {'int': 2815} |
| `chromeRenderers` | {'int': 2815} |
| `chromeTabs` | {'int': 2815} |
| `chromeTabsProbedProfiles` | {'int': 2815} |
| `chromeUtilityPssKb` | {'int': 2815} |
| `desktopPssKb` | {'int': 2815} |
| `hostPssKb` | {'int': 2815} |
| `initMode` | {'str': 2815} |
| `kind` | {'str': 2815} |
| `memAvailableKb` | {'int': 2815} |
| `memTotalKb` | {'int': 2815} |
| `memoryTuning` | {'bool': 2815} |
| `otherPssKb` | {'int': 2815} |
| `processes` | {'int': 2815} |
| `pssFallbackProcesses` | {'int': 2815} |
| `pssShmemKb` | {'int': 2815} |
| `shmemKb` | {'int': 2815} |
| `systemdProcesses` | {'int': 2815} |
| `systemdPssKb` | {'int': 2815} |
| `tmpfsDevShmKb` | {'int': 2815} |
| `tmpfsOtherKb` | {'int': 2815} |
| `tmpfsRunKb` | {'int': 2815} |
| `tmpfsRunUserKb` | {'int': 2815} |
| `tmpfsTailnetKb` | {'int': 2815} |
| `tmpfsTotalUsedKb` | {'int': 2815} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2815} |
| `boundedLogPssKb` | {'int': 2815} |
| `boxNodeOtherPssKb` | {'int': 2815} |
| `boxSystemPssKb` | {'int': 2815} |
| `cookiePersistPssKb` | {'int': 2815} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2815} |
| `desktopOtherPssKb` | {'int': 2815} |
| `egressTunnelPssKb` | {'int': 2815} |
| `execDaemonPrimaryPssKb` | {'int': 2815} |
| `execDaemonWindowProcesses` | {'int': 2815} |
| `execDaemonWindowPssKb` | {'int': 2815} |
| `exitWatchPssKb` | {'int': 2815} |
| `kind` | {'str': 2815} |
| `memoryTuning` | {'bool': 2815} |
| `memoryWatchPssKb` | {'int': 2815} |
| `picomPssKb` | {'int': 2815} |
| `playwrightServerPssKb` | {'int': 2815} |
| `playwrightWorkerPssKb` | {'int': 2815} |
| `sandHostPssKb` | {'int': 2815} |
| `sessionSyncPssKb` | {'int': 2815} |
| `storeFusePssKb` | {'int': 2815} |
| `supervisorPssKb` | {'int': 2815} |
| `systemdJournaldPssKb` | {'int': 2815} |
| `systemdOtherPssKb` | {'int': 2815} |
| `trustAnchorsPssKb` | {'int': 2815} |
| `uaGovernorPssKb` | {'int': 2815} |
| `unrecognizedNodeProcesses` | {'int': 2815} |
| `unrecognizedNodePssKb` | {'int': 2815} |
| `unrecognizedOtherPssKb` | {'int': 2815} |
| `webBotAuthPssKb` | {'int': 2815} |
| `websockifyPssKb` | {'int': 2815} |
| `windowRouterPssKb` | {'int': 2815} |
| `x11vncPssKb` | {'int': 2815} |
| `xfcePanelPssKb` | {'int': 2815} |
| `xfwm4PssKb` | {'int': 2815} |
| `xvfbPssKb` | {'int': 2815} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 564} |
| `kind` | {'str': 564} |
| `source` | {'str': 564} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2815 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
