# sandbox_telemetry_parse — 2027-01-02 17:38:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8084682 lines=11546
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5215 |
| `process_role_sample` | 5215 |
| `store_fuse_start` | 1102 |
| `egress_tunnel` | 9 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5215} |
| `chromeGpuPssKb` | {'int': 5215} |
| `chromeOtherPssKb` | {'int': 5215} |
| `chromeProcesses` | {'int': 5215} |
| `chromeProfiles` | {'int': 5215} |
| `chromeRendererMaxPssKb` | {'int': 5215} |
| `chromeRendererPssKb` | {'int': 5215} |
| `chromeRenderers` | {'int': 5215} |
| `chromeTabs` | {'int': 5215} |
| `chromeTabsProbedProfiles` | {'int': 5215} |
| `chromeUtilityPssKb` | {'int': 5215} |
| `desktopPssKb` | {'int': 5215} |
| `hostPssKb` | {'int': 5215} |
| `initMode` | {'str': 5215} |
| `kind` | {'str': 5215} |
| `memAvailableKb` | {'int': 5215} |
| `memTotalKb` | {'int': 5215} |
| `memoryTuning` | {'bool': 5215} |
| `otherPssKb` | {'int': 5215} |
| `processes` | {'int': 5215} |
| `pssFallbackProcesses` | {'int': 5215} |
| `pssShmemKb` | {'int': 5215} |
| `shmemKb` | {'int': 5215} |
| `systemdProcesses` | {'int': 5215} |
| `systemdPssKb` | {'int': 5215} |
| `tmpfsDevShmKb` | {'int': 5215} |
| `tmpfsOtherKb` | {'int': 5215} |
| `tmpfsRunKb` | {'int': 5215} |
| `tmpfsRunUserKb` | {'int': 5215} |
| `tmpfsTailnetKb` | {'int': 5215} |
| `tmpfsTotalUsedKb` | {'int': 5215} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5215} |
| `boundedLogPssKb` | {'int': 5215} |
| `boxNodeOtherPssKb` | {'int': 5215} |
| `boxSystemPssKb` | {'int': 5215} |
| `cookiePersistPssKb` | {'int': 5215} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5215} |
| `desktopOtherPssKb` | {'int': 5215} |
| `egressTunnelPssKb` | {'int': 5215} |
| `execDaemonPrimaryPssKb` | {'int': 5215} |
| `execDaemonWindowProcesses` | {'int': 5215} |
| `execDaemonWindowPssKb` | {'int': 5215} |
| `exitWatchPssKb` | {'int': 5215} |
| `kind` | {'str': 5215} |
| `memoryTuning` | {'bool': 5215} |
| `memoryWatchPssKb` | {'int': 5215} |
| `picomPssKb` | {'int': 5215} |
| `playwrightServerPssKb` | {'int': 5215} |
| `playwrightWorkerPssKb` | {'int': 5215} |
| `sandHostPssKb` | {'int': 5215} |
| `sessionSyncPssKb` | {'int': 5215} |
| `storeFusePssKb` | {'int': 5215} |
| `supervisorPssKb` | {'int': 5215} |
| `systemdJournaldPssKb` | {'int': 5215} |
| `systemdOtherPssKb` | {'int': 5215} |
| `trustAnchorsPssKb` | {'int': 5215} |
| `uaGovernorPssKb` | {'int': 5215} |
| `unrecognizedNodeProcesses` | {'int': 5215} |
| `unrecognizedNodePssKb` | {'int': 5215} |
| `unrecognizedOtherPssKb` | {'int': 5215} |
| `webBotAuthPssKb` | {'int': 5215} |
| `websockifyPssKb` | {'int': 5215} |
| `windowRouterPssKb` | {'int': 5215} |
| `x11vncPssKb` | {'int': 5215} |
| `xfcePanelPssKb` | {'int': 5215} |
| `xfwm4PssKb` | {'int': 5215} |
| `xvfbPssKb` | {'int': 5215} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1102} |
| `kind` | {'str': 1102} |
| `source` | {'str': 1102} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5215 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
