# sandbox_telemetry_parse — 2026-12-29 17:29:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1817809 lines=2590
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1173 |
| `process_role_sample` | 1173 |
| `store_fuse_start` | 236 |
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
| `chromeBrowserPssKb` | {'int': 1173} |
| `chromeGpuPssKb` | {'int': 1173} |
| `chromeOtherPssKb` | {'int': 1173} |
| `chromeProcesses` | {'int': 1173} |
| `chromeProfiles` | {'int': 1173} |
| `chromeRendererMaxPssKb` | {'int': 1173} |
| `chromeRendererPssKb` | {'int': 1173} |
| `chromeRenderers` | {'int': 1173} |
| `chromeTabs` | {'int': 1173} |
| `chromeTabsProbedProfiles` | {'int': 1173} |
| `chromeUtilityPssKb` | {'int': 1173} |
| `desktopPssKb` | {'int': 1173} |
| `hostPssKb` | {'int': 1173} |
| `initMode` | {'str': 1173} |
| `kind` | {'str': 1173} |
| `memAvailableKb` | {'int': 1173} |
| `memTotalKb` | {'int': 1173} |
| `memoryTuning` | {'bool': 1173} |
| `otherPssKb` | {'int': 1173} |
| `processes` | {'int': 1173} |
| `pssFallbackProcesses` | {'int': 1173} |
| `pssShmemKb` | {'int': 1173} |
| `shmemKb` | {'int': 1173} |
| `systemdProcesses` | {'int': 1173} |
| `systemdPssKb` | {'int': 1173} |
| `tmpfsDevShmKb` | {'int': 1173} |
| `tmpfsOtherKb` | {'int': 1173} |
| `tmpfsRunKb` | {'int': 1173} |
| `tmpfsRunUserKb` | {'int': 1173} |
| `tmpfsTailnetKb` | {'int': 1173} |
| `tmpfsTotalUsedKb` | {'int': 1173} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1173} |
| `boundedLogPssKb` | {'int': 1173} |
| `boxNodeOtherPssKb` | {'int': 1173} |
| `boxSystemPssKb` | {'int': 1173} |
| `cookiePersistPssKb` | {'int': 1173} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1173} |
| `desktopOtherPssKb` | {'int': 1173} |
| `egressTunnelPssKb` | {'int': 1173} |
| `execDaemonPrimaryPssKb` | {'int': 1173} |
| `execDaemonWindowProcesses` | {'int': 1173} |
| `execDaemonWindowPssKb` | {'int': 1173} |
| `exitWatchPssKb` | {'int': 1173} |
| `kind` | {'str': 1173} |
| `memoryTuning` | {'bool': 1173} |
| `memoryWatchPssKb` | {'int': 1173} |
| `picomPssKb` | {'int': 1173} |
| `playwrightServerPssKb` | {'int': 1173} |
| `playwrightWorkerPssKb` | {'int': 1173} |
| `sandHostPssKb` | {'int': 1173} |
| `sessionSyncPssKb` | {'int': 1173} |
| `storeFusePssKb` | {'int': 1173} |
| `supervisorPssKb` | {'int': 1173} |
| `systemdJournaldPssKb` | {'int': 1173} |
| `systemdOtherPssKb` | {'int': 1173} |
| `trustAnchorsPssKb` | {'int': 1173} |
| `uaGovernorPssKb` | {'int': 1173} |
| `unrecognizedNodeProcesses` | {'int': 1173} |
| `unrecognizedNodePssKb` | {'int': 1173} |
| `unrecognizedOtherPssKb` | {'int': 1173} |
| `webBotAuthPssKb` | {'int': 1173} |
| `websockifyPssKb` | {'int': 1173} |
| `windowRouterPssKb` | {'int': 1173} |
| `x11vncPssKb` | {'int': 1173} |
| `xfcePanelPssKb` | {'int': 1173} |
| `xfwm4PssKb` | {'int': 1173} |
| `xvfbPssKb` | {'int': 1173} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 236} |
| `kind` | {'str': 236} |
| `source` | {'str': 236} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1173 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
