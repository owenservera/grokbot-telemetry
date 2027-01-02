# sandbox_telemetry_parse — 2027-01-02 15:47:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7945404 lines=11351
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5125 |
| `process_role_sample` | 5125 |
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
| `chromeBrowserPssKb` | {'int': 5125} |
| `chromeGpuPssKb` | {'int': 5125} |
| `chromeOtherPssKb` | {'int': 5125} |
| `chromeProcesses` | {'int': 5125} |
| `chromeProfiles` | {'int': 5125} |
| `chromeRendererMaxPssKb` | {'int': 5125} |
| `chromeRendererPssKb` | {'int': 5125} |
| `chromeRenderers` | {'int': 5125} |
| `chromeTabs` | {'int': 5125} |
| `chromeTabsProbedProfiles` | {'int': 5125} |
| `chromeUtilityPssKb` | {'int': 5125} |
| `desktopPssKb` | {'int': 5125} |
| `hostPssKb` | {'int': 5125} |
| `initMode` | {'str': 5125} |
| `kind` | {'str': 5125} |
| `memAvailableKb` | {'int': 5125} |
| `memTotalKb` | {'int': 5125} |
| `memoryTuning` | {'bool': 5125} |
| `otherPssKb` | {'int': 5125} |
| `processes` | {'int': 5125} |
| `pssFallbackProcesses` | {'int': 5125} |
| `pssShmemKb` | {'int': 5125} |
| `shmemKb` | {'int': 5125} |
| `systemdProcesses` | {'int': 5125} |
| `systemdPssKb` | {'int': 5125} |
| `tmpfsDevShmKb` | {'int': 5125} |
| `tmpfsOtherKb` | {'int': 5125} |
| `tmpfsRunKb` | {'int': 5125} |
| `tmpfsRunUserKb` | {'int': 5125} |
| `tmpfsTailnetKb` | {'int': 5125} |
| `tmpfsTotalUsedKb` | {'int': 5125} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5125} |
| `boundedLogPssKb` | {'int': 5125} |
| `boxNodeOtherPssKb` | {'int': 5125} |
| `boxSystemPssKb` | {'int': 5125} |
| `cookiePersistPssKb` | {'int': 5125} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5125} |
| `desktopOtherPssKb` | {'int': 5125} |
| `egressTunnelPssKb` | {'int': 5125} |
| `execDaemonPrimaryPssKb` | {'int': 5125} |
| `execDaemonWindowProcesses` | {'int': 5125} |
| `execDaemonWindowPssKb` | {'int': 5125} |
| `exitWatchPssKb` | {'int': 5125} |
| `kind` | {'str': 5125} |
| `memoryTuning` | {'bool': 5125} |
| `memoryWatchPssKb` | {'int': 5125} |
| `picomPssKb` | {'int': 5125} |
| `playwrightServerPssKb` | {'int': 5125} |
| `playwrightWorkerPssKb` | {'int': 5125} |
| `sandHostPssKb` | {'int': 5125} |
| `sessionSyncPssKb` | {'int': 5125} |
| `storeFusePssKb` | {'int': 5125} |
| `supervisorPssKb` | {'int': 5125} |
| `systemdJournaldPssKb` | {'int': 5125} |
| `systemdOtherPssKb` | {'int': 5125} |
| `trustAnchorsPssKb` | {'int': 5125} |
| `uaGovernorPssKb` | {'int': 5125} |
| `unrecognizedNodeProcesses` | {'int': 5125} |
| `unrecognizedNodePssKb` | {'int': 5125} |
| `unrecognizedOtherPssKb` | {'int': 5125} |
| `webBotAuthPssKb` | {'int': 5125} |
| `websockifyPssKb` | {'int': 5125} |
| `windowRouterPssKb` | {'int': 5125} |
| `x11vncPssKb` | {'int': 5125} |
| `xfcePanelPssKb` | {'int': 5125} |
| `xfwm4PssKb` | {'int': 5125} |
| `xvfbPssKb` | {'int': 5125} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1089} |
| `kind` | {'str': 1089} |
| `source` | {'str': 1089} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5125 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
