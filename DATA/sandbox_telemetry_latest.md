# sandbox_telemetry_parse — 2026-12-31 10:46:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4540167 lines=6459
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2930 |
| `process_role_sample` | 2930 |
| `store_fuse_start` | 587 |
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
| `chromeBrowserPssKb` | {'int': 2930} |
| `chromeGpuPssKb` | {'int': 2930} |
| `chromeOtherPssKb` | {'int': 2930} |
| `chromeProcesses` | {'int': 2930} |
| `chromeProfiles` | {'int': 2930} |
| `chromeRendererMaxPssKb` | {'int': 2930} |
| `chromeRendererPssKb` | {'int': 2930} |
| `chromeRenderers` | {'int': 2930} |
| `chromeTabs` | {'int': 2930} |
| `chromeTabsProbedProfiles` | {'int': 2930} |
| `chromeUtilityPssKb` | {'int': 2930} |
| `desktopPssKb` | {'int': 2930} |
| `hostPssKb` | {'int': 2930} |
| `initMode` | {'str': 2930} |
| `kind` | {'str': 2930} |
| `memAvailableKb` | {'int': 2930} |
| `memTotalKb` | {'int': 2930} |
| `memoryTuning` | {'bool': 2930} |
| `otherPssKb` | {'int': 2930} |
| `processes` | {'int': 2930} |
| `pssFallbackProcesses` | {'int': 2930} |
| `pssShmemKb` | {'int': 2930} |
| `shmemKb` | {'int': 2930} |
| `systemdProcesses` | {'int': 2930} |
| `systemdPssKb` | {'int': 2930} |
| `tmpfsDevShmKb` | {'int': 2930} |
| `tmpfsOtherKb` | {'int': 2930} |
| `tmpfsRunKb` | {'int': 2930} |
| `tmpfsRunUserKb` | {'int': 2930} |
| `tmpfsTailnetKb` | {'int': 2930} |
| `tmpfsTotalUsedKb` | {'int': 2930} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2930} |
| `boundedLogPssKb` | {'int': 2930} |
| `boxNodeOtherPssKb` | {'int': 2930} |
| `boxSystemPssKb` | {'int': 2930} |
| `cookiePersistPssKb` | {'int': 2930} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2930} |
| `desktopOtherPssKb` | {'int': 2930} |
| `egressTunnelPssKb` | {'int': 2930} |
| `execDaemonPrimaryPssKb` | {'int': 2930} |
| `execDaemonWindowProcesses` | {'int': 2930} |
| `execDaemonWindowPssKb` | {'int': 2930} |
| `exitWatchPssKb` | {'int': 2930} |
| `kind` | {'str': 2930} |
| `memoryTuning` | {'bool': 2930} |
| `memoryWatchPssKb` | {'int': 2930} |
| `picomPssKb` | {'int': 2930} |
| `playwrightServerPssKb` | {'int': 2930} |
| `playwrightWorkerPssKb` | {'int': 2930} |
| `sandHostPssKb` | {'int': 2930} |
| `sessionSyncPssKb` | {'int': 2930} |
| `storeFusePssKb` | {'int': 2930} |
| `supervisorPssKb` | {'int': 2930} |
| `systemdJournaldPssKb` | {'int': 2930} |
| `systemdOtherPssKb` | {'int': 2930} |
| `trustAnchorsPssKb` | {'int': 2930} |
| `uaGovernorPssKb` | {'int': 2930} |
| `unrecognizedNodeProcesses` | {'int': 2930} |
| `unrecognizedNodePssKb` | {'int': 2930} |
| `unrecognizedOtherPssKb` | {'int': 2930} |
| `webBotAuthPssKb` | {'int': 2930} |
| `websockifyPssKb` | {'int': 2930} |
| `windowRouterPssKb` | {'int': 2930} |
| `x11vncPssKb` | {'int': 2930} |
| `xfcePanelPssKb` | {'int': 2930} |
| `xfwm4PssKb` | {'int': 2930} |
| `xvfbPssKb` | {'int': 2930} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 587} |
| `kind` | {'str': 587} |
| `source` | {'str': 587} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2930 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
