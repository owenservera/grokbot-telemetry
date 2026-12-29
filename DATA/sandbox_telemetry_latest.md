# sandbox_telemetry_parse — 2026-12-29 14:32:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1612129 lines=2301
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1040 |
| `process_role_sample` | 1040 |
| `store_fuse_start` | 213 |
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
| `chromeBrowserPssKb` | {'int': 1040} |
| `chromeGpuPssKb` | {'int': 1040} |
| `chromeOtherPssKb` | {'int': 1040} |
| `chromeProcesses` | {'int': 1040} |
| `chromeProfiles` | {'int': 1040} |
| `chromeRendererMaxPssKb` | {'int': 1040} |
| `chromeRendererPssKb` | {'int': 1040} |
| `chromeRenderers` | {'int': 1040} |
| `chromeTabs` | {'int': 1040} |
| `chromeTabsProbedProfiles` | {'int': 1040} |
| `chromeUtilityPssKb` | {'int': 1040} |
| `desktopPssKb` | {'int': 1040} |
| `hostPssKb` | {'int': 1040} |
| `initMode` | {'str': 1040} |
| `kind` | {'str': 1040} |
| `memAvailableKb` | {'int': 1040} |
| `memTotalKb` | {'int': 1040} |
| `memoryTuning` | {'bool': 1040} |
| `otherPssKb` | {'int': 1040} |
| `processes` | {'int': 1040} |
| `pssFallbackProcesses` | {'int': 1040} |
| `pssShmemKb` | {'int': 1040} |
| `shmemKb` | {'int': 1040} |
| `systemdProcesses` | {'int': 1040} |
| `systemdPssKb` | {'int': 1040} |
| `tmpfsDevShmKb` | {'int': 1040} |
| `tmpfsOtherKb` | {'int': 1040} |
| `tmpfsRunKb` | {'int': 1040} |
| `tmpfsRunUserKb` | {'int': 1040} |
| `tmpfsTailnetKb` | {'int': 1040} |
| `tmpfsTotalUsedKb` | {'int': 1040} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1040} |
| `boundedLogPssKb` | {'int': 1040} |
| `boxNodeOtherPssKb` | {'int': 1040} |
| `boxSystemPssKb` | {'int': 1040} |
| `cookiePersistPssKb` | {'int': 1040} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1040} |
| `desktopOtherPssKb` | {'int': 1040} |
| `egressTunnelPssKb` | {'int': 1040} |
| `execDaemonPrimaryPssKb` | {'int': 1040} |
| `execDaemonWindowProcesses` | {'int': 1040} |
| `execDaemonWindowPssKb` | {'int': 1040} |
| `exitWatchPssKb` | {'int': 1040} |
| `kind` | {'str': 1040} |
| `memoryTuning` | {'bool': 1040} |
| `memoryWatchPssKb` | {'int': 1040} |
| `picomPssKb` | {'int': 1040} |
| `playwrightServerPssKb` | {'int': 1040} |
| `playwrightWorkerPssKb` | {'int': 1040} |
| `sandHostPssKb` | {'int': 1040} |
| `sessionSyncPssKb` | {'int': 1040} |
| `storeFusePssKb` | {'int': 1040} |
| `supervisorPssKb` | {'int': 1040} |
| `systemdJournaldPssKb` | {'int': 1040} |
| `systemdOtherPssKb` | {'int': 1040} |
| `trustAnchorsPssKb` | {'int': 1040} |
| `uaGovernorPssKb` | {'int': 1040} |
| `unrecognizedNodeProcesses` | {'int': 1040} |
| `unrecognizedNodePssKb` | {'int': 1040} |
| `unrecognizedOtherPssKb` | {'int': 1040} |
| `webBotAuthPssKb` | {'int': 1040} |
| `websockifyPssKb` | {'int': 1040} |
| `windowRouterPssKb` | {'int': 1040} |
| `x11vncPssKb` | {'int': 1040} |
| `xfcePanelPssKb` | {'int': 1040} |
| `xfwm4PssKb` | {'int': 1040} |
| `xvfbPssKb` | {'int': 1040} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 213} |
| `kind` | {'str': 213} |
| `source` | {'str': 213} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1040 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
