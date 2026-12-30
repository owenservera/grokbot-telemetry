# sandbox_telemetry_parse — 2026-12-30 05:56:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2658237 lines=3773
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1716 |
| `process_role_sample` | 1716 |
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
| `chromeBrowserPssKb` | {'int': 1716} |
| `chromeGpuPssKb` | {'int': 1716} |
| `chromeOtherPssKb` | {'int': 1716} |
| `chromeProcesses` | {'int': 1716} |
| `chromeProfiles` | {'int': 1716} |
| `chromeRendererMaxPssKb` | {'int': 1716} |
| `chromeRendererPssKb` | {'int': 1716} |
| `chromeRenderers` | {'int': 1716} |
| `chromeTabs` | {'int': 1716} |
| `chromeTabsProbedProfiles` | {'int': 1716} |
| `chromeUtilityPssKb` | {'int': 1716} |
| `desktopPssKb` | {'int': 1716} |
| `hostPssKb` | {'int': 1716} |
| `initMode` | {'str': 1716} |
| `kind` | {'str': 1716} |
| `memAvailableKb` | {'int': 1716} |
| `memTotalKb` | {'int': 1716} |
| `memoryTuning` | {'bool': 1716} |
| `otherPssKb` | {'int': 1716} |
| `processes` | {'int': 1716} |
| `pssFallbackProcesses` | {'int': 1716} |
| `pssShmemKb` | {'int': 1716} |
| `shmemKb` | {'int': 1716} |
| `systemdProcesses` | {'int': 1716} |
| `systemdPssKb` | {'int': 1716} |
| `tmpfsDevShmKb` | {'int': 1716} |
| `tmpfsOtherKb` | {'int': 1716} |
| `tmpfsRunKb` | {'int': 1716} |
| `tmpfsRunUserKb` | {'int': 1716} |
| `tmpfsTailnetKb` | {'int': 1716} |
| `tmpfsTotalUsedKb` | {'int': 1716} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1716} |
| `boundedLogPssKb` | {'int': 1716} |
| `boxNodeOtherPssKb` | {'int': 1716} |
| `boxSystemPssKb` | {'int': 1716} |
| `cookiePersistPssKb` | {'int': 1716} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1716} |
| `desktopOtherPssKb` | {'int': 1716} |
| `egressTunnelPssKb` | {'int': 1716} |
| `execDaemonPrimaryPssKb` | {'int': 1716} |
| `execDaemonWindowProcesses` | {'int': 1716} |
| `execDaemonWindowPssKb` | {'int': 1716} |
| `exitWatchPssKb` | {'int': 1716} |
| `kind` | {'str': 1716} |
| `memoryTuning` | {'bool': 1716} |
| `memoryWatchPssKb` | {'int': 1716} |
| `picomPssKb` | {'int': 1716} |
| `playwrightServerPssKb` | {'int': 1716} |
| `playwrightWorkerPssKb` | {'int': 1716} |
| `sandHostPssKb` | {'int': 1716} |
| `sessionSyncPssKb` | {'int': 1716} |
| `storeFusePssKb` | {'int': 1716} |
| `supervisorPssKb` | {'int': 1716} |
| `systemdJournaldPssKb` | {'int': 1716} |
| `systemdOtherPssKb` | {'int': 1716} |
| `trustAnchorsPssKb` | {'int': 1716} |
| `uaGovernorPssKb` | {'int': 1716} |
| `unrecognizedNodeProcesses` | {'int': 1716} |
| `unrecognizedNodePssKb` | {'int': 1716} |
| `unrecognizedOtherPssKb` | {'int': 1716} |
| `webBotAuthPssKb` | {'int': 1716} |
| `websockifyPssKb` | {'int': 1716} |
| `windowRouterPssKb` | {'int': 1716} |
| `x11vncPssKb` | {'int': 1716} |
| `xfcePanelPssKb` | {'int': 1716} |
| `xfwm4PssKb` | {'int': 1716} |
| `xvfbPssKb` | {'int': 1716} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1716 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
