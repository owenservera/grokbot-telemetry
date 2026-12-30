# sandbox_telemetry_parse — 2026-12-30 14:49:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3246981 lines=4609
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2096 |
| `process_role_sample` | 2096 |
| `store_fuse_start` | 409 |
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
| `chromeBrowserPssKb` | {'int': 2096} |
| `chromeGpuPssKb` | {'int': 2096} |
| `chromeOtherPssKb` | {'int': 2096} |
| `chromeProcesses` | {'int': 2096} |
| `chromeProfiles` | {'int': 2096} |
| `chromeRendererMaxPssKb` | {'int': 2096} |
| `chromeRendererPssKb` | {'int': 2096} |
| `chromeRenderers` | {'int': 2096} |
| `chromeTabs` | {'int': 2096} |
| `chromeTabsProbedProfiles` | {'int': 2096} |
| `chromeUtilityPssKb` | {'int': 2096} |
| `desktopPssKb` | {'int': 2096} |
| `hostPssKb` | {'int': 2096} |
| `initMode` | {'str': 2096} |
| `kind` | {'str': 2096} |
| `memAvailableKb` | {'int': 2096} |
| `memTotalKb` | {'int': 2096} |
| `memoryTuning` | {'bool': 2096} |
| `otherPssKb` | {'int': 2096} |
| `processes` | {'int': 2096} |
| `pssFallbackProcesses` | {'int': 2096} |
| `pssShmemKb` | {'int': 2096} |
| `shmemKb` | {'int': 2096} |
| `systemdProcesses` | {'int': 2096} |
| `systemdPssKb` | {'int': 2096} |
| `tmpfsDevShmKb` | {'int': 2096} |
| `tmpfsOtherKb` | {'int': 2096} |
| `tmpfsRunKb` | {'int': 2096} |
| `tmpfsRunUserKb` | {'int': 2096} |
| `tmpfsTailnetKb` | {'int': 2096} |
| `tmpfsTotalUsedKb` | {'int': 2096} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2096} |
| `boundedLogPssKb` | {'int': 2096} |
| `boxNodeOtherPssKb` | {'int': 2096} |
| `boxSystemPssKb` | {'int': 2096} |
| `cookiePersistPssKb` | {'int': 2096} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2096} |
| `desktopOtherPssKb` | {'int': 2096} |
| `egressTunnelPssKb` | {'int': 2096} |
| `execDaemonPrimaryPssKb` | {'int': 2096} |
| `execDaemonWindowProcesses` | {'int': 2096} |
| `execDaemonWindowPssKb` | {'int': 2096} |
| `exitWatchPssKb` | {'int': 2096} |
| `kind` | {'str': 2096} |
| `memoryTuning` | {'bool': 2096} |
| `memoryWatchPssKb` | {'int': 2096} |
| `picomPssKb` | {'int': 2096} |
| `playwrightServerPssKb` | {'int': 2096} |
| `playwrightWorkerPssKb` | {'int': 2096} |
| `sandHostPssKb` | {'int': 2096} |
| `sessionSyncPssKb` | {'int': 2096} |
| `storeFusePssKb` | {'int': 2096} |
| `supervisorPssKb` | {'int': 2096} |
| `systemdJournaldPssKb` | {'int': 2096} |
| `systemdOtherPssKb` | {'int': 2096} |
| `trustAnchorsPssKb` | {'int': 2096} |
| `uaGovernorPssKb` | {'int': 2096} |
| `unrecognizedNodeProcesses` | {'int': 2096} |
| `unrecognizedNodePssKb` | {'int': 2096} |
| `unrecognizedOtherPssKb` | {'int': 2096} |
| `webBotAuthPssKb` | {'int': 2096} |
| `websockifyPssKb` | {'int': 2096} |
| `windowRouterPssKb` | {'int': 2096} |
| `x11vncPssKb` | {'int': 2096} |
| `xfcePanelPssKb` | {'int': 2096} |
| `xfwm4PssKb` | {'int': 2096} |
| `xvfbPssKb` | {'int': 2096} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 409} |
| `kind` | {'str': 409} |
| `source` | {'str': 409} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2096 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
