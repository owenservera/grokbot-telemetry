# sandbox_telemetry_parse — 2026-12-30 13:09:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3139893 lines=4455
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2027 |
| `process_role_sample` | 2027 |
| `store_fuse_start` | 393 |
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
| `chromeBrowserPssKb` | {'int': 2027} |
| `chromeGpuPssKb` | {'int': 2027} |
| `chromeOtherPssKb` | {'int': 2027} |
| `chromeProcesses` | {'int': 2027} |
| `chromeProfiles` | {'int': 2027} |
| `chromeRendererMaxPssKb` | {'int': 2027} |
| `chromeRendererPssKb` | {'int': 2027} |
| `chromeRenderers` | {'int': 2027} |
| `chromeTabs` | {'int': 2027} |
| `chromeTabsProbedProfiles` | {'int': 2027} |
| `chromeUtilityPssKb` | {'int': 2027} |
| `desktopPssKb` | {'int': 2027} |
| `hostPssKb` | {'int': 2027} |
| `initMode` | {'str': 2027} |
| `kind` | {'str': 2027} |
| `memAvailableKb` | {'int': 2027} |
| `memTotalKb` | {'int': 2027} |
| `memoryTuning` | {'bool': 2027} |
| `otherPssKb` | {'int': 2027} |
| `processes` | {'int': 2027} |
| `pssFallbackProcesses` | {'int': 2027} |
| `pssShmemKb` | {'int': 2027} |
| `shmemKb` | {'int': 2027} |
| `systemdProcesses` | {'int': 2027} |
| `systemdPssKb` | {'int': 2027} |
| `tmpfsDevShmKb` | {'int': 2027} |
| `tmpfsOtherKb` | {'int': 2027} |
| `tmpfsRunKb` | {'int': 2027} |
| `tmpfsRunUserKb` | {'int': 2027} |
| `tmpfsTailnetKb` | {'int': 2027} |
| `tmpfsTotalUsedKb` | {'int': 2027} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2027} |
| `boundedLogPssKb` | {'int': 2027} |
| `boxNodeOtherPssKb` | {'int': 2027} |
| `boxSystemPssKb` | {'int': 2027} |
| `cookiePersistPssKb` | {'int': 2027} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2027} |
| `desktopOtherPssKb` | {'int': 2027} |
| `egressTunnelPssKb` | {'int': 2027} |
| `execDaemonPrimaryPssKb` | {'int': 2027} |
| `execDaemonWindowProcesses` | {'int': 2027} |
| `execDaemonWindowPssKb` | {'int': 2027} |
| `exitWatchPssKb` | {'int': 2027} |
| `kind` | {'str': 2027} |
| `memoryTuning` | {'bool': 2027} |
| `memoryWatchPssKb` | {'int': 2027} |
| `picomPssKb` | {'int': 2027} |
| `playwrightServerPssKb` | {'int': 2027} |
| `playwrightWorkerPssKb` | {'int': 2027} |
| `sandHostPssKb` | {'int': 2027} |
| `sessionSyncPssKb` | {'int': 2027} |
| `storeFusePssKb` | {'int': 2027} |
| `supervisorPssKb` | {'int': 2027} |
| `systemdJournaldPssKb` | {'int': 2027} |
| `systemdOtherPssKb` | {'int': 2027} |
| `trustAnchorsPssKb` | {'int': 2027} |
| `uaGovernorPssKb` | {'int': 2027} |
| `unrecognizedNodeProcesses` | {'int': 2027} |
| `unrecognizedNodePssKb` | {'int': 2027} |
| `unrecognizedOtherPssKb` | {'int': 2027} |
| `webBotAuthPssKb` | {'int': 2027} |
| `websockifyPssKb` | {'int': 2027} |
| `windowRouterPssKb` | {'int': 2027} |
| `x11vncPssKb` | {'int': 2027} |
| `xfcePanelPssKb` | {'int': 2027} |
| `xfwm4PssKb` | {'int': 2027} |
| `xvfbPssKb` | {'int': 2027} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 393} |
| `kind` | {'str': 393} |
| `source` | {'str': 393} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2027 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
