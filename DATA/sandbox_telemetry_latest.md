# sandbox_telemetry_parse — 2027-01-02 15:44:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7940796 lines=11345
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5122 |
| `process_role_sample` | 5122 |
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
| `chromeBrowserPssKb` | {'int': 5122} |
| `chromeGpuPssKb` | {'int': 5122} |
| `chromeOtherPssKb` | {'int': 5122} |
| `chromeProcesses` | {'int': 5122} |
| `chromeProfiles` | {'int': 5122} |
| `chromeRendererMaxPssKb` | {'int': 5122} |
| `chromeRendererPssKb` | {'int': 5122} |
| `chromeRenderers` | {'int': 5122} |
| `chromeTabs` | {'int': 5122} |
| `chromeTabsProbedProfiles` | {'int': 5122} |
| `chromeUtilityPssKb` | {'int': 5122} |
| `desktopPssKb` | {'int': 5122} |
| `hostPssKb` | {'int': 5122} |
| `initMode` | {'str': 5122} |
| `kind` | {'str': 5122} |
| `memAvailableKb` | {'int': 5122} |
| `memTotalKb` | {'int': 5122} |
| `memoryTuning` | {'bool': 5122} |
| `otherPssKb` | {'int': 5122} |
| `processes` | {'int': 5122} |
| `pssFallbackProcesses` | {'int': 5122} |
| `pssShmemKb` | {'int': 5122} |
| `shmemKb` | {'int': 5122} |
| `systemdProcesses` | {'int': 5122} |
| `systemdPssKb` | {'int': 5122} |
| `tmpfsDevShmKb` | {'int': 5122} |
| `tmpfsOtherKb` | {'int': 5122} |
| `tmpfsRunKb` | {'int': 5122} |
| `tmpfsRunUserKb` | {'int': 5122} |
| `tmpfsTailnetKb` | {'int': 5122} |
| `tmpfsTotalUsedKb` | {'int': 5122} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5122} |
| `boundedLogPssKb` | {'int': 5122} |
| `boxNodeOtherPssKb` | {'int': 5122} |
| `boxSystemPssKb` | {'int': 5122} |
| `cookiePersistPssKb` | {'int': 5122} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5122} |
| `desktopOtherPssKb` | {'int': 5122} |
| `egressTunnelPssKb` | {'int': 5122} |
| `execDaemonPrimaryPssKb` | {'int': 5122} |
| `execDaemonWindowProcesses` | {'int': 5122} |
| `execDaemonWindowPssKb` | {'int': 5122} |
| `exitWatchPssKb` | {'int': 5122} |
| `kind` | {'str': 5122} |
| `memoryTuning` | {'bool': 5122} |
| `memoryWatchPssKb` | {'int': 5122} |
| `picomPssKb` | {'int': 5122} |
| `playwrightServerPssKb` | {'int': 5122} |
| `playwrightWorkerPssKb` | {'int': 5122} |
| `sandHostPssKb` | {'int': 5122} |
| `sessionSyncPssKb` | {'int': 5122} |
| `storeFusePssKb` | {'int': 5122} |
| `supervisorPssKb` | {'int': 5122} |
| `systemdJournaldPssKb` | {'int': 5122} |
| `systemdOtherPssKb` | {'int': 5122} |
| `trustAnchorsPssKb` | {'int': 5122} |
| `uaGovernorPssKb` | {'int': 5122} |
| `unrecognizedNodeProcesses` | {'int': 5122} |
| `unrecognizedNodePssKb` | {'int': 5122} |
| `unrecognizedOtherPssKb` | {'int': 5122} |
| `webBotAuthPssKb` | {'int': 5122} |
| `websockifyPssKb` | {'int': 5122} |
| `windowRouterPssKb` | {'int': 5122} |
| `x11vncPssKb` | {'int': 5122} |
| `xfcePanelPssKb` | {'int': 5122} |
| `xfwm4PssKb` | {'int': 5122} |
| `xvfbPssKb` | {'int': 5122} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1089} |
| `kind` | {'str': 1089} |
| `source` | {'str': 1089} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5122 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
