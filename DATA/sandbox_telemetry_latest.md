# sandbox_telemetry_parse — 2027-01-02 04:40:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7228871 lines=10326
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4663 |
| `process_role_sample` | 4663 |
| `store_fuse_start` | 988 |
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
| `chromeBrowserPssKb` | {'int': 4663} |
| `chromeGpuPssKb` | {'int': 4663} |
| `chromeOtherPssKb` | {'int': 4663} |
| `chromeProcesses` | {'int': 4663} |
| `chromeProfiles` | {'int': 4663} |
| `chromeRendererMaxPssKb` | {'int': 4663} |
| `chromeRendererPssKb` | {'int': 4663} |
| `chromeRenderers` | {'int': 4663} |
| `chromeTabs` | {'int': 4663} |
| `chromeTabsProbedProfiles` | {'int': 4663} |
| `chromeUtilityPssKb` | {'int': 4663} |
| `desktopPssKb` | {'int': 4663} |
| `hostPssKb` | {'int': 4663} |
| `initMode` | {'str': 4663} |
| `kind` | {'str': 4663} |
| `memAvailableKb` | {'int': 4663} |
| `memTotalKb` | {'int': 4663} |
| `memoryTuning` | {'bool': 4663} |
| `otherPssKb` | {'int': 4663} |
| `processes` | {'int': 4663} |
| `pssFallbackProcesses` | {'int': 4663} |
| `pssShmemKb` | {'int': 4663} |
| `shmemKb` | {'int': 4663} |
| `systemdProcesses` | {'int': 4663} |
| `systemdPssKb` | {'int': 4663} |
| `tmpfsDevShmKb` | {'int': 4663} |
| `tmpfsOtherKb` | {'int': 4663} |
| `tmpfsRunKb` | {'int': 4663} |
| `tmpfsRunUserKb` | {'int': 4663} |
| `tmpfsTailnetKb` | {'int': 4663} |
| `tmpfsTotalUsedKb` | {'int': 4663} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4663} |
| `boundedLogPssKb` | {'int': 4663} |
| `boxNodeOtherPssKb` | {'int': 4663} |
| `boxSystemPssKb` | {'int': 4663} |
| `cookiePersistPssKb` | {'int': 4663} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4663} |
| `desktopOtherPssKb` | {'int': 4663} |
| `egressTunnelPssKb` | {'int': 4663} |
| `execDaemonPrimaryPssKb` | {'int': 4663} |
| `execDaemonWindowProcesses` | {'int': 4663} |
| `execDaemonWindowPssKb` | {'int': 4663} |
| `exitWatchPssKb` | {'int': 4663} |
| `kind` | {'str': 4663} |
| `memoryTuning` | {'bool': 4663} |
| `memoryWatchPssKb` | {'int': 4663} |
| `picomPssKb` | {'int': 4663} |
| `playwrightServerPssKb` | {'int': 4663} |
| `playwrightWorkerPssKb` | {'int': 4663} |
| `sandHostPssKb` | {'int': 4663} |
| `sessionSyncPssKb` | {'int': 4663} |
| `storeFusePssKb` | {'int': 4663} |
| `supervisorPssKb` | {'int': 4663} |
| `systemdJournaldPssKb` | {'int': 4663} |
| `systemdOtherPssKb` | {'int': 4663} |
| `trustAnchorsPssKb` | {'int': 4663} |
| `uaGovernorPssKb` | {'int': 4663} |
| `unrecognizedNodeProcesses` | {'int': 4663} |
| `unrecognizedNodePssKb` | {'int': 4663} |
| `unrecognizedOtherPssKb` | {'int': 4663} |
| `webBotAuthPssKb` | {'int': 4663} |
| `websockifyPssKb` | {'int': 4663} |
| `windowRouterPssKb` | {'int': 4663} |
| `x11vncPssKb` | {'int': 4663} |
| `xfcePanelPssKb` | {'int': 4663} |
| `xfwm4PssKb` | {'int': 4663} |
| `xvfbPssKb` | {'int': 4663} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 988} |
| `kind` | {'str': 988} |
| `source` | {'str': 988} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4663 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
