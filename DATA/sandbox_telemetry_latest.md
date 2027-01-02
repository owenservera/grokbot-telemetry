# sandbox_telemetry_parse — 2027-01-02 10:24:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7594919 lines=10851
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4899 |
| `process_role_sample` | 4899 |
| `store_fuse_start` | 1041 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4899} |
| `chromeGpuPssKb` | {'int': 4899} |
| `chromeOtherPssKb` | {'int': 4899} |
| `chromeProcesses` | {'int': 4899} |
| `chromeProfiles` | {'int': 4899} |
| `chromeRendererMaxPssKb` | {'int': 4899} |
| `chromeRendererPssKb` | {'int': 4899} |
| `chromeRenderers` | {'int': 4899} |
| `chromeTabs` | {'int': 4899} |
| `chromeTabsProbedProfiles` | {'int': 4899} |
| `chromeUtilityPssKb` | {'int': 4899} |
| `desktopPssKb` | {'int': 4899} |
| `hostPssKb` | {'int': 4899} |
| `initMode` | {'str': 4899} |
| `kind` | {'str': 4899} |
| `memAvailableKb` | {'int': 4899} |
| `memTotalKb` | {'int': 4899} |
| `memoryTuning` | {'bool': 4899} |
| `otherPssKb` | {'int': 4899} |
| `processes` | {'int': 4899} |
| `pssFallbackProcesses` | {'int': 4899} |
| `pssShmemKb` | {'int': 4899} |
| `shmemKb` | {'int': 4899} |
| `systemdProcesses` | {'int': 4899} |
| `systemdPssKb` | {'int': 4899} |
| `tmpfsDevShmKb` | {'int': 4899} |
| `tmpfsOtherKb` | {'int': 4899} |
| `tmpfsRunKb` | {'int': 4899} |
| `tmpfsRunUserKb` | {'int': 4899} |
| `tmpfsTailnetKb` | {'int': 4899} |
| `tmpfsTotalUsedKb` | {'int': 4899} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4899} |
| `boundedLogPssKb` | {'int': 4899} |
| `boxNodeOtherPssKb` | {'int': 4899} |
| `boxSystemPssKb` | {'int': 4899} |
| `cookiePersistPssKb` | {'int': 4899} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4899} |
| `desktopOtherPssKb` | {'int': 4899} |
| `egressTunnelPssKb` | {'int': 4899} |
| `execDaemonPrimaryPssKb` | {'int': 4899} |
| `execDaemonWindowProcesses` | {'int': 4899} |
| `execDaemonWindowPssKb` | {'int': 4899} |
| `exitWatchPssKb` | {'int': 4899} |
| `kind` | {'str': 4899} |
| `memoryTuning` | {'bool': 4899} |
| `memoryWatchPssKb` | {'int': 4899} |
| `picomPssKb` | {'int': 4899} |
| `playwrightServerPssKb` | {'int': 4899} |
| `playwrightWorkerPssKb` | {'int': 4899} |
| `sandHostPssKb` | {'int': 4899} |
| `sessionSyncPssKb` | {'int': 4899} |
| `storeFusePssKb` | {'int': 4899} |
| `supervisorPssKb` | {'int': 4899} |
| `systemdJournaldPssKb` | {'int': 4899} |
| `systemdOtherPssKb` | {'int': 4899} |
| `trustAnchorsPssKb` | {'int': 4899} |
| `uaGovernorPssKb` | {'int': 4899} |
| `unrecognizedNodeProcesses` | {'int': 4899} |
| `unrecognizedNodePssKb` | {'int': 4899} |
| `unrecognizedOtherPssKb` | {'int': 4899} |
| `webBotAuthPssKb` | {'int': 4899} |
| `websockifyPssKb` | {'int': 4899} |
| `windowRouterPssKb` | {'int': 4899} |
| `x11vncPssKb` | {'int': 4899} |
| `xfcePanelPssKb` | {'int': 4899} |
| `xfwm4PssKb` | {'int': 4899} |
| `xvfbPssKb` | {'int': 4899} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1041} |
| `kind` | {'str': 1041} |
| `source` | {'str': 1041} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4899 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
