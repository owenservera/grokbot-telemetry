# sandbox_telemetry_parse — 2026-12-30 00:05:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2262107 lines=3216
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1460 |
| `process_role_sample` | 1460 |
| `store_fuse_start` | 288 |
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
| `chromeBrowserPssKb` | {'int': 1460} |
| `chromeGpuPssKb` | {'int': 1460} |
| `chromeOtherPssKb` | {'int': 1460} |
| `chromeProcesses` | {'int': 1460} |
| `chromeProfiles` | {'int': 1460} |
| `chromeRendererMaxPssKb` | {'int': 1460} |
| `chromeRendererPssKb` | {'int': 1460} |
| `chromeRenderers` | {'int': 1460} |
| `chromeTabs` | {'int': 1460} |
| `chromeTabsProbedProfiles` | {'int': 1460} |
| `chromeUtilityPssKb` | {'int': 1460} |
| `desktopPssKb` | {'int': 1460} |
| `hostPssKb` | {'int': 1460} |
| `initMode` | {'str': 1460} |
| `kind` | {'str': 1460} |
| `memAvailableKb` | {'int': 1460} |
| `memTotalKb` | {'int': 1460} |
| `memoryTuning` | {'bool': 1460} |
| `otherPssKb` | {'int': 1460} |
| `processes` | {'int': 1460} |
| `pssFallbackProcesses` | {'int': 1460} |
| `pssShmemKb` | {'int': 1460} |
| `shmemKb` | {'int': 1460} |
| `systemdProcesses` | {'int': 1460} |
| `systemdPssKb` | {'int': 1460} |
| `tmpfsDevShmKb` | {'int': 1460} |
| `tmpfsOtherKb` | {'int': 1460} |
| `tmpfsRunKb` | {'int': 1460} |
| `tmpfsRunUserKb` | {'int': 1460} |
| `tmpfsTailnetKb` | {'int': 1460} |
| `tmpfsTotalUsedKb` | {'int': 1460} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1460} |
| `boundedLogPssKb` | {'int': 1460} |
| `boxNodeOtherPssKb` | {'int': 1460} |
| `boxSystemPssKb` | {'int': 1460} |
| `cookiePersistPssKb` | {'int': 1460} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1460} |
| `desktopOtherPssKb` | {'int': 1460} |
| `egressTunnelPssKb` | {'int': 1460} |
| `execDaemonPrimaryPssKb` | {'int': 1460} |
| `execDaemonWindowProcesses` | {'int': 1460} |
| `execDaemonWindowPssKb` | {'int': 1460} |
| `exitWatchPssKb` | {'int': 1460} |
| `kind` | {'str': 1460} |
| `memoryTuning` | {'bool': 1460} |
| `memoryWatchPssKb` | {'int': 1460} |
| `picomPssKb` | {'int': 1460} |
| `playwrightServerPssKb` | {'int': 1460} |
| `playwrightWorkerPssKb` | {'int': 1460} |
| `sandHostPssKb` | {'int': 1460} |
| `sessionSyncPssKb` | {'int': 1460} |
| `storeFusePssKb` | {'int': 1460} |
| `supervisorPssKb` | {'int': 1460} |
| `systemdJournaldPssKb` | {'int': 1460} |
| `systemdOtherPssKb` | {'int': 1460} |
| `trustAnchorsPssKb` | {'int': 1460} |
| `uaGovernorPssKb` | {'int': 1460} |
| `unrecognizedNodeProcesses` | {'int': 1460} |
| `unrecognizedNodePssKb` | {'int': 1460} |
| `unrecognizedOtherPssKb` | {'int': 1460} |
| `webBotAuthPssKb` | {'int': 1460} |
| `websockifyPssKb` | {'int': 1460} |
| `windowRouterPssKb` | {'int': 1460} |
| `x11vncPssKb` | {'int': 1460} |
| `xfcePanelPssKb` | {'int': 1460} |
| `xfwm4PssKb` | {'int': 1460} |
| `xvfbPssKb` | {'int': 1460} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 288} |
| `kind` | {'str': 288} |
| `source` | {'str': 288} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1460 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
