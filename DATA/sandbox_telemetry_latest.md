# sandbox_telemetry_parse — 2026-12-30 19:06:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3518396 lines=4999
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2271 |
| `process_role_sample` | 2271 |
| `store_fuse_start` | 449 |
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
| `chromeBrowserPssKb` | {'int': 2271} |
| `chromeGpuPssKb` | {'int': 2271} |
| `chromeOtherPssKb` | {'int': 2271} |
| `chromeProcesses` | {'int': 2271} |
| `chromeProfiles` | {'int': 2271} |
| `chromeRendererMaxPssKb` | {'int': 2271} |
| `chromeRendererPssKb` | {'int': 2271} |
| `chromeRenderers` | {'int': 2271} |
| `chromeTabs` | {'int': 2271} |
| `chromeTabsProbedProfiles` | {'int': 2271} |
| `chromeUtilityPssKb` | {'int': 2271} |
| `desktopPssKb` | {'int': 2271} |
| `hostPssKb` | {'int': 2271} |
| `initMode` | {'str': 2271} |
| `kind` | {'str': 2271} |
| `memAvailableKb` | {'int': 2271} |
| `memTotalKb` | {'int': 2271} |
| `memoryTuning` | {'bool': 2271} |
| `otherPssKb` | {'int': 2271} |
| `processes` | {'int': 2271} |
| `pssFallbackProcesses` | {'int': 2271} |
| `pssShmemKb` | {'int': 2271} |
| `shmemKb` | {'int': 2271} |
| `systemdProcesses` | {'int': 2271} |
| `systemdPssKb` | {'int': 2271} |
| `tmpfsDevShmKb` | {'int': 2271} |
| `tmpfsOtherKb` | {'int': 2271} |
| `tmpfsRunKb` | {'int': 2271} |
| `tmpfsRunUserKb` | {'int': 2271} |
| `tmpfsTailnetKb` | {'int': 2271} |
| `tmpfsTotalUsedKb` | {'int': 2271} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2271} |
| `boundedLogPssKb` | {'int': 2271} |
| `boxNodeOtherPssKb` | {'int': 2271} |
| `boxSystemPssKb` | {'int': 2271} |
| `cookiePersistPssKb` | {'int': 2271} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2271} |
| `desktopOtherPssKb` | {'int': 2271} |
| `egressTunnelPssKb` | {'int': 2271} |
| `execDaemonPrimaryPssKb` | {'int': 2271} |
| `execDaemonWindowProcesses` | {'int': 2271} |
| `execDaemonWindowPssKb` | {'int': 2271} |
| `exitWatchPssKb` | {'int': 2271} |
| `kind` | {'str': 2271} |
| `memoryTuning` | {'bool': 2271} |
| `memoryWatchPssKb` | {'int': 2271} |
| `picomPssKb` | {'int': 2271} |
| `playwrightServerPssKb` | {'int': 2271} |
| `playwrightWorkerPssKb` | {'int': 2271} |
| `sandHostPssKb` | {'int': 2271} |
| `sessionSyncPssKb` | {'int': 2271} |
| `storeFusePssKb` | {'int': 2271} |
| `supervisorPssKb` | {'int': 2271} |
| `systemdJournaldPssKb` | {'int': 2271} |
| `systemdOtherPssKb` | {'int': 2271} |
| `trustAnchorsPssKb` | {'int': 2271} |
| `uaGovernorPssKb` | {'int': 2271} |
| `unrecognizedNodeProcesses` | {'int': 2271} |
| `unrecognizedNodePssKb` | {'int': 2271} |
| `unrecognizedOtherPssKb` | {'int': 2271} |
| `webBotAuthPssKb` | {'int': 2271} |
| `websockifyPssKb` | {'int': 2271} |
| `windowRouterPssKb` | {'int': 2271} |
| `x11vncPssKb` | {'int': 2271} |
| `xfcePanelPssKb` | {'int': 2271} |
| `xfwm4PssKb` | {'int': 2271} |
| `xvfbPssKb` | {'int': 2271} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 449} |
| `kind` | {'str': 449} |
| `source` | {'str': 449} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2271 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
