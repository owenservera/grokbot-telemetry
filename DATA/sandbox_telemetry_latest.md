# sandbox_telemetry_parse — 2026-12-30 06:06:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2672034 lines=3791
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1725 |
| `process_role_sample` | 1725 |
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
| `chromeBrowserPssKb` | {'int': 1725} |
| `chromeGpuPssKb` | {'int': 1725} |
| `chromeOtherPssKb` | {'int': 1725} |
| `chromeProcesses` | {'int': 1725} |
| `chromeProfiles` | {'int': 1725} |
| `chromeRendererMaxPssKb` | {'int': 1725} |
| `chromeRendererPssKb` | {'int': 1725} |
| `chromeRenderers` | {'int': 1725} |
| `chromeTabs` | {'int': 1725} |
| `chromeTabsProbedProfiles` | {'int': 1725} |
| `chromeUtilityPssKb` | {'int': 1725} |
| `desktopPssKb` | {'int': 1725} |
| `hostPssKb` | {'int': 1725} |
| `initMode` | {'str': 1725} |
| `kind` | {'str': 1725} |
| `memAvailableKb` | {'int': 1725} |
| `memTotalKb` | {'int': 1725} |
| `memoryTuning` | {'bool': 1725} |
| `otherPssKb` | {'int': 1725} |
| `processes` | {'int': 1725} |
| `pssFallbackProcesses` | {'int': 1725} |
| `pssShmemKb` | {'int': 1725} |
| `shmemKb` | {'int': 1725} |
| `systemdProcesses` | {'int': 1725} |
| `systemdPssKb` | {'int': 1725} |
| `tmpfsDevShmKb` | {'int': 1725} |
| `tmpfsOtherKb` | {'int': 1725} |
| `tmpfsRunKb` | {'int': 1725} |
| `tmpfsRunUserKb` | {'int': 1725} |
| `tmpfsTailnetKb` | {'int': 1725} |
| `tmpfsTotalUsedKb` | {'int': 1725} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1725} |
| `boundedLogPssKb` | {'int': 1725} |
| `boxNodeOtherPssKb` | {'int': 1725} |
| `boxSystemPssKb` | {'int': 1725} |
| `cookiePersistPssKb` | {'int': 1725} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1725} |
| `desktopOtherPssKb` | {'int': 1725} |
| `egressTunnelPssKb` | {'int': 1725} |
| `execDaemonPrimaryPssKb` | {'int': 1725} |
| `execDaemonWindowProcesses` | {'int': 1725} |
| `execDaemonWindowPssKb` | {'int': 1725} |
| `exitWatchPssKb` | {'int': 1725} |
| `kind` | {'str': 1725} |
| `memoryTuning` | {'bool': 1725} |
| `memoryWatchPssKb` | {'int': 1725} |
| `picomPssKb` | {'int': 1725} |
| `playwrightServerPssKb` | {'int': 1725} |
| `playwrightWorkerPssKb` | {'int': 1725} |
| `sandHostPssKb` | {'int': 1725} |
| `sessionSyncPssKb` | {'int': 1725} |
| `storeFusePssKb` | {'int': 1725} |
| `supervisorPssKb` | {'int': 1725} |
| `systemdJournaldPssKb` | {'int': 1725} |
| `systemdOtherPssKb` | {'int': 1725} |
| `trustAnchorsPssKb` | {'int': 1725} |
| `uaGovernorPssKb` | {'int': 1725} |
| `unrecognizedNodeProcesses` | {'int': 1725} |
| `unrecognizedNodePssKb` | {'int': 1725} |
| `unrecognizedOtherPssKb` | {'int': 1725} |
| `webBotAuthPssKb` | {'int': 1725} |
| `websockifyPssKb` | {'int': 1725} |
| `windowRouterPssKb` | {'int': 1725} |
| `x11vncPssKb` | {'int': 1725} |
| `xfcePanelPssKb` | {'int': 1725} |
| `xfwm4PssKb` | {'int': 1725} |
| `xvfbPssKb` | {'int': 1725} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1725 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
