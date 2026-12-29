# sandbox_telemetry_parse — 2026-12-29 07:45:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1182941 lines=1688
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 763 |
| `process_role_sample` | 763 |
| `store_fuse_start` | 154 |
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
| `chromeBrowserPssKb` | {'int': 763} |
| `chromeGpuPssKb` | {'int': 763} |
| `chromeOtherPssKb` | {'int': 763} |
| `chromeProcesses` | {'int': 763} |
| `chromeProfiles` | {'int': 763} |
| `chromeRendererMaxPssKb` | {'int': 763} |
| `chromeRendererPssKb` | {'int': 763} |
| `chromeRenderers` | {'int': 763} |
| `chromeTabs` | {'int': 763} |
| `chromeTabsProbedProfiles` | {'int': 763} |
| `chromeUtilityPssKb` | {'int': 763} |
| `desktopPssKb` | {'int': 763} |
| `hostPssKb` | {'int': 763} |
| `initMode` | {'str': 763} |
| `kind` | {'str': 763} |
| `memAvailableKb` | {'int': 763} |
| `memTotalKb` | {'int': 763} |
| `memoryTuning` | {'bool': 763} |
| `otherPssKb` | {'int': 763} |
| `processes` | {'int': 763} |
| `pssFallbackProcesses` | {'int': 763} |
| `pssShmemKb` | {'int': 763} |
| `shmemKb` | {'int': 763} |
| `systemdProcesses` | {'int': 763} |
| `systemdPssKb` | {'int': 763} |
| `tmpfsDevShmKb` | {'int': 763} |
| `tmpfsOtherKb` | {'int': 763} |
| `tmpfsRunKb` | {'int': 763} |
| `tmpfsRunUserKb` | {'int': 763} |
| `tmpfsTailnetKb` | {'int': 763} |
| `tmpfsTotalUsedKb` | {'int': 763} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 763} |
| `boundedLogPssKb` | {'int': 763} |
| `boxNodeOtherPssKb` | {'int': 763} |
| `boxSystemPssKb` | {'int': 763} |
| `cookiePersistPssKb` | {'int': 763} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 763} |
| `desktopOtherPssKb` | {'int': 763} |
| `egressTunnelPssKb` | {'int': 763} |
| `execDaemonPrimaryPssKb` | {'int': 763} |
| `execDaemonWindowProcesses` | {'int': 763} |
| `execDaemonWindowPssKb` | {'int': 763} |
| `exitWatchPssKb` | {'int': 763} |
| `kind` | {'str': 763} |
| `memoryTuning` | {'bool': 763} |
| `memoryWatchPssKb` | {'int': 763} |
| `picomPssKb` | {'int': 763} |
| `playwrightServerPssKb` | {'int': 763} |
| `playwrightWorkerPssKb` | {'int': 763} |
| `sandHostPssKb` | {'int': 763} |
| `sessionSyncPssKb` | {'int': 763} |
| `storeFusePssKb` | {'int': 763} |
| `supervisorPssKb` | {'int': 763} |
| `systemdJournaldPssKb` | {'int': 763} |
| `systemdOtherPssKb` | {'int': 763} |
| `trustAnchorsPssKb` | {'int': 763} |
| `uaGovernorPssKb` | {'int': 763} |
| `unrecognizedNodeProcesses` | {'int': 763} |
| `unrecognizedNodePssKb` | {'int': 763} |
| `unrecognizedOtherPssKb` | {'int': 763} |
| `webBotAuthPssKb` | {'int': 763} |
| `websockifyPssKb` | {'int': 763} |
| `windowRouterPssKb` | {'int': 763} |
| `x11vncPssKb` | {'int': 763} |
| `xfcePanelPssKb` | {'int': 763} |
| `xfwm4PssKb` | {'int': 763} |
| `xvfbPssKb` | {'int': 763} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 154} |
| `kind` | {'str': 154} |
| `source` | {'str': 154} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=763 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
