# sandbox_telemetry_parse — 2026-12-30 05:51:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2649039 lines=3761
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1710 |
| `process_role_sample` | 1710 |
| `store_fuse_start` | 333 |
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
| `chromeBrowserPssKb` | {'int': 1710} |
| `chromeGpuPssKb` | {'int': 1710} |
| `chromeOtherPssKb` | {'int': 1710} |
| `chromeProcesses` | {'int': 1710} |
| `chromeProfiles` | {'int': 1710} |
| `chromeRendererMaxPssKb` | {'int': 1710} |
| `chromeRendererPssKb` | {'int': 1710} |
| `chromeRenderers` | {'int': 1710} |
| `chromeTabs` | {'int': 1710} |
| `chromeTabsProbedProfiles` | {'int': 1710} |
| `chromeUtilityPssKb` | {'int': 1710} |
| `desktopPssKb` | {'int': 1710} |
| `hostPssKb` | {'int': 1710} |
| `initMode` | {'str': 1710} |
| `kind` | {'str': 1710} |
| `memAvailableKb` | {'int': 1710} |
| `memTotalKb` | {'int': 1710} |
| `memoryTuning` | {'bool': 1710} |
| `otherPssKb` | {'int': 1710} |
| `processes` | {'int': 1710} |
| `pssFallbackProcesses` | {'int': 1710} |
| `pssShmemKb` | {'int': 1710} |
| `shmemKb` | {'int': 1710} |
| `systemdProcesses` | {'int': 1710} |
| `systemdPssKb` | {'int': 1710} |
| `tmpfsDevShmKb` | {'int': 1710} |
| `tmpfsOtherKb` | {'int': 1710} |
| `tmpfsRunKb` | {'int': 1710} |
| `tmpfsRunUserKb` | {'int': 1710} |
| `tmpfsTailnetKb` | {'int': 1710} |
| `tmpfsTotalUsedKb` | {'int': 1710} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1710} |
| `boundedLogPssKb` | {'int': 1710} |
| `boxNodeOtherPssKb` | {'int': 1710} |
| `boxSystemPssKb` | {'int': 1710} |
| `cookiePersistPssKb` | {'int': 1710} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1710} |
| `desktopOtherPssKb` | {'int': 1710} |
| `egressTunnelPssKb` | {'int': 1710} |
| `execDaemonPrimaryPssKb` | {'int': 1710} |
| `execDaemonWindowProcesses` | {'int': 1710} |
| `execDaemonWindowPssKb` | {'int': 1710} |
| `exitWatchPssKb` | {'int': 1710} |
| `kind` | {'str': 1710} |
| `memoryTuning` | {'bool': 1710} |
| `memoryWatchPssKb` | {'int': 1710} |
| `picomPssKb` | {'int': 1710} |
| `playwrightServerPssKb` | {'int': 1710} |
| `playwrightWorkerPssKb` | {'int': 1710} |
| `sandHostPssKb` | {'int': 1710} |
| `sessionSyncPssKb` | {'int': 1710} |
| `storeFusePssKb` | {'int': 1710} |
| `supervisorPssKb` | {'int': 1710} |
| `systemdJournaldPssKb` | {'int': 1710} |
| `systemdOtherPssKb` | {'int': 1710} |
| `trustAnchorsPssKb` | {'int': 1710} |
| `uaGovernorPssKb` | {'int': 1710} |
| `unrecognizedNodeProcesses` | {'int': 1710} |
| `unrecognizedNodePssKb` | {'int': 1710} |
| `unrecognizedOtherPssKb` | {'int': 1710} |
| `webBotAuthPssKb` | {'int': 1710} |
| `websockifyPssKb` | {'int': 1710} |
| `windowRouterPssKb` | {'int': 1710} |
| `x11vncPssKb` | {'int': 1710} |
| `xfcePanelPssKb` | {'int': 1710} |
| `xfwm4PssKb` | {'int': 1710} |
| `xvfbPssKb` | {'int': 1710} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1710 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
