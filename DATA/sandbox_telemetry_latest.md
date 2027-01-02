# sandbox_telemetry_parse — 2027-01-02 07:50:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7429225 lines=10616
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4792 |
| `process_role_sample` | 4792 |
| `store_fuse_start` | 1020 |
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
| `chromeBrowserPssKb` | {'int': 4792} |
| `chromeGpuPssKb` | {'int': 4792} |
| `chromeOtherPssKb` | {'int': 4792} |
| `chromeProcesses` | {'int': 4792} |
| `chromeProfiles` | {'int': 4792} |
| `chromeRendererMaxPssKb` | {'int': 4792} |
| `chromeRendererPssKb` | {'int': 4792} |
| `chromeRenderers` | {'int': 4792} |
| `chromeTabs` | {'int': 4792} |
| `chromeTabsProbedProfiles` | {'int': 4792} |
| `chromeUtilityPssKb` | {'int': 4792} |
| `desktopPssKb` | {'int': 4792} |
| `hostPssKb` | {'int': 4792} |
| `initMode` | {'str': 4792} |
| `kind` | {'str': 4792} |
| `memAvailableKb` | {'int': 4792} |
| `memTotalKb` | {'int': 4792} |
| `memoryTuning` | {'bool': 4792} |
| `otherPssKb` | {'int': 4792} |
| `processes` | {'int': 4792} |
| `pssFallbackProcesses` | {'int': 4792} |
| `pssShmemKb` | {'int': 4792} |
| `shmemKb` | {'int': 4792} |
| `systemdProcesses` | {'int': 4792} |
| `systemdPssKb` | {'int': 4792} |
| `tmpfsDevShmKb` | {'int': 4792} |
| `tmpfsOtherKb` | {'int': 4792} |
| `tmpfsRunKb` | {'int': 4792} |
| `tmpfsRunUserKb` | {'int': 4792} |
| `tmpfsTailnetKb` | {'int': 4792} |
| `tmpfsTotalUsedKb` | {'int': 4792} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4792} |
| `boundedLogPssKb` | {'int': 4792} |
| `boxNodeOtherPssKb` | {'int': 4792} |
| `boxSystemPssKb` | {'int': 4792} |
| `cookiePersistPssKb` | {'int': 4792} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4792} |
| `desktopOtherPssKb` | {'int': 4792} |
| `egressTunnelPssKb` | {'int': 4792} |
| `execDaemonPrimaryPssKb` | {'int': 4792} |
| `execDaemonWindowProcesses` | {'int': 4792} |
| `execDaemonWindowPssKb` | {'int': 4792} |
| `exitWatchPssKb` | {'int': 4792} |
| `kind` | {'str': 4792} |
| `memoryTuning` | {'bool': 4792} |
| `memoryWatchPssKb` | {'int': 4792} |
| `picomPssKb` | {'int': 4792} |
| `playwrightServerPssKb` | {'int': 4792} |
| `playwrightWorkerPssKb` | {'int': 4792} |
| `sandHostPssKb` | {'int': 4792} |
| `sessionSyncPssKb` | {'int': 4792} |
| `storeFusePssKb` | {'int': 4792} |
| `supervisorPssKb` | {'int': 4792} |
| `systemdJournaldPssKb` | {'int': 4792} |
| `systemdOtherPssKb` | {'int': 4792} |
| `trustAnchorsPssKb` | {'int': 4792} |
| `uaGovernorPssKb` | {'int': 4792} |
| `unrecognizedNodeProcesses` | {'int': 4792} |
| `unrecognizedNodePssKb` | {'int': 4792} |
| `unrecognizedOtherPssKb` | {'int': 4792} |
| `webBotAuthPssKb` | {'int': 4792} |
| `websockifyPssKb` | {'int': 4792} |
| `windowRouterPssKb` | {'int': 4792} |
| `x11vncPssKb` | {'int': 4792} |
| `xfcePanelPssKb` | {'int': 4792} |
| `xfwm4PssKb` | {'int': 4792} |
| `xvfbPssKb` | {'int': 4792} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1020} |
| `kind` | {'str': 1020} |
| `source` | {'str': 1020} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4792 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
