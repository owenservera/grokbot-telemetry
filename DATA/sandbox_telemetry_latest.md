# sandbox_telemetry_parse — 2026-12-29 20:27:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2025041 lines=2879
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1307 |
| `process_role_sample` | 1307 |
| `store_fuse_start` | 257 |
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
| `chromeBrowserPssKb` | {'int': 1307} |
| `chromeGpuPssKb` | {'int': 1307} |
| `chromeOtherPssKb` | {'int': 1307} |
| `chromeProcesses` | {'int': 1307} |
| `chromeProfiles` | {'int': 1307} |
| `chromeRendererMaxPssKb` | {'int': 1307} |
| `chromeRendererPssKb` | {'int': 1307} |
| `chromeRenderers` | {'int': 1307} |
| `chromeTabs` | {'int': 1307} |
| `chromeTabsProbedProfiles` | {'int': 1307} |
| `chromeUtilityPssKb` | {'int': 1307} |
| `desktopPssKb` | {'int': 1307} |
| `hostPssKb` | {'int': 1307} |
| `initMode` | {'str': 1307} |
| `kind` | {'str': 1307} |
| `memAvailableKb` | {'int': 1307} |
| `memTotalKb` | {'int': 1307} |
| `memoryTuning` | {'bool': 1307} |
| `otherPssKb` | {'int': 1307} |
| `processes` | {'int': 1307} |
| `pssFallbackProcesses` | {'int': 1307} |
| `pssShmemKb` | {'int': 1307} |
| `shmemKb` | {'int': 1307} |
| `systemdProcesses` | {'int': 1307} |
| `systemdPssKb` | {'int': 1307} |
| `tmpfsDevShmKb` | {'int': 1307} |
| `tmpfsOtherKb` | {'int': 1307} |
| `tmpfsRunKb` | {'int': 1307} |
| `tmpfsRunUserKb` | {'int': 1307} |
| `tmpfsTailnetKb` | {'int': 1307} |
| `tmpfsTotalUsedKb` | {'int': 1307} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1307} |
| `boundedLogPssKb` | {'int': 1307} |
| `boxNodeOtherPssKb` | {'int': 1307} |
| `boxSystemPssKb` | {'int': 1307} |
| `cookiePersistPssKb` | {'int': 1307} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1307} |
| `desktopOtherPssKb` | {'int': 1307} |
| `egressTunnelPssKb` | {'int': 1307} |
| `execDaemonPrimaryPssKb` | {'int': 1307} |
| `execDaemonWindowProcesses` | {'int': 1307} |
| `execDaemonWindowPssKb` | {'int': 1307} |
| `exitWatchPssKb` | {'int': 1307} |
| `kind` | {'str': 1307} |
| `memoryTuning` | {'bool': 1307} |
| `memoryWatchPssKb` | {'int': 1307} |
| `picomPssKb` | {'int': 1307} |
| `playwrightServerPssKb` | {'int': 1307} |
| `playwrightWorkerPssKb` | {'int': 1307} |
| `sandHostPssKb` | {'int': 1307} |
| `sessionSyncPssKb` | {'int': 1307} |
| `storeFusePssKb` | {'int': 1307} |
| `supervisorPssKb` | {'int': 1307} |
| `systemdJournaldPssKb` | {'int': 1307} |
| `systemdOtherPssKb` | {'int': 1307} |
| `trustAnchorsPssKb` | {'int': 1307} |
| `uaGovernorPssKb` | {'int': 1307} |
| `unrecognizedNodeProcesses` | {'int': 1307} |
| `unrecognizedNodePssKb` | {'int': 1307} |
| `unrecognizedOtherPssKb` | {'int': 1307} |
| `webBotAuthPssKb` | {'int': 1307} |
| `websockifyPssKb` | {'int': 1307} |
| `windowRouterPssKb` | {'int': 1307} |
| `x11vncPssKb` | {'int': 1307} |
| `xfcePanelPssKb` | {'int': 1307} |
| `xfwm4PssKb` | {'int': 1307} |
| `xvfbPssKb` | {'int': 1307} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 257} |
| `kind` | {'str': 257} |
| `source` | {'str': 257} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1307 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
