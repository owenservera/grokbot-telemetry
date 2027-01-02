# sandbox_telemetry_parse — 2027-01-02 15:42:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7937724 lines=11341
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5120 |
| `process_role_sample` | 5120 |
| `store_fuse_start` | 1089 |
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
| `chromeBrowserPssKb` | {'int': 5120} |
| `chromeGpuPssKb` | {'int': 5120} |
| `chromeOtherPssKb` | {'int': 5120} |
| `chromeProcesses` | {'int': 5120} |
| `chromeProfiles` | {'int': 5120} |
| `chromeRendererMaxPssKb` | {'int': 5120} |
| `chromeRendererPssKb` | {'int': 5120} |
| `chromeRenderers` | {'int': 5120} |
| `chromeTabs` | {'int': 5120} |
| `chromeTabsProbedProfiles` | {'int': 5120} |
| `chromeUtilityPssKb` | {'int': 5120} |
| `desktopPssKb` | {'int': 5120} |
| `hostPssKb` | {'int': 5120} |
| `initMode` | {'str': 5120} |
| `kind` | {'str': 5120} |
| `memAvailableKb` | {'int': 5120} |
| `memTotalKb` | {'int': 5120} |
| `memoryTuning` | {'bool': 5120} |
| `otherPssKb` | {'int': 5120} |
| `processes` | {'int': 5120} |
| `pssFallbackProcesses` | {'int': 5120} |
| `pssShmemKb` | {'int': 5120} |
| `shmemKb` | {'int': 5120} |
| `systemdProcesses` | {'int': 5120} |
| `systemdPssKb` | {'int': 5120} |
| `tmpfsDevShmKb` | {'int': 5120} |
| `tmpfsOtherKb` | {'int': 5120} |
| `tmpfsRunKb` | {'int': 5120} |
| `tmpfsRunUserKb` | {'int': 5120} |
| `tmpfsTailnetKb` | {'int': 5120} |
| `tmpfsTotalUsedKb` | {'int': 5120} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5120} |
| `boundedLogPssKb` | {'int': 5120} |
| `boxNodeOtherPssKb` | {'int': 5120} |
| `boxSystemPssKb` | {'int': 5120} |
| `cookiePersistPssKb` | {'int': 5120} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5120} |
| `desktopOtherPssKb` | {'int': 5120} |
| `egressTunnelPssKb` | {'int': 5120} |
| `execDaemonPrimaryPssKb` | {'int': 5120} |
| `execDaemonWindowProcesses` | {'int': 5120} |
| `execDaemonWindowPssKb` | {'int': 5120} |
| `exitWatchPssKb` | {'int': 5120} |
| `kind` | {'str': 5120} |
| `memoryTuning` | {'bool': 5120} |
| `memoryWatchPssKb` | {'int': 5120} |
| `picomPssKb` | {'int': 5120} |
| `playwrightServerPssKb` | {'int': 5120} |
| `playwrightWorkerPssKb` | {'int': 5120} |
| `sandHostPssKb` | {'int': 5120} |
| `sessionSyncPssKb` | {'int': 5120} |
| `storeFusePssKb` | {'int': 5120} |
| `supervisorPssKb` | {'int': 5120} |
| `systemdJournaldPssKb` | {'int': 5120} |
| `systemdOtherPssKb` | {'int': 5120} |
| `trustAnchorsPssKb` | {'int': 5120} |
| `uaGovernorPssKb` | {'int': 5120} |
| `unrecognizedNodeProcesses` | {'int': 5120} |
| `unrecognizedNodePssKb` | {'int': 5120} |
| `unrecognizedOtherPssKb` | {'int': 5120} |
| `webBotAuthPssKb` | {'int': 5120} |
| `websockifyPssKb` | {'int': 5120} |
| `windowRouterPssKb` | {'int': 5120} |
| `x11vncPssKb` | {'int': 5120} |
| `xfcePanelPssKb` | {'int': 5120} |
| `xfwm4PssKb` | {'int': 5120} |
| `xvfbPssKb` | {'int': 5120} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1089} |
| `kind` | {'str': 1089} |
| `source` | {'str': 1089} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5120 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
