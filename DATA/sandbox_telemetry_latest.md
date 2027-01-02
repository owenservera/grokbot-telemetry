# sandbox_telemetry_parse — 2027-01-02 13:14:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7785709 lines=11124
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5022 |
| `process_role_sample` | 5022 |
| `store_fuse_start` | 1068 |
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
| `chromeBrowserPssKb` | {'int': 5022} |
| `chromeGpuPssKb` | {'int': 5022} |
| `chromeOtherPssKb` | {'int': 5022} |
| `chromeProcesses` | {'int': 5022} |
| `chromeProfiles` | {'int': 5022} |
| `chromeRendererMaxPssKb` | {'int': 5022} |
| `chromeRendererPssKb` | {'int': 5022} |
| `chromeRenderers` | {'int': 5022} |
| `chromeTabs` | {'int': 5022} |
| `chromeTabsProbedProfiles` | {'int': 5022} |
| `chromeUtilityPssKb` | {'int': 5022} |
| `desktopPssKb` | {'int': 5022} |
| `hostPssKb` | {'int': 5022} |
| `initMode` | {'str': 5022} |
| `kind` | {'str': 5022} |
| `memAvailableKb` | {'int': 5022} |
| `memTotalKb` | {'int': 5022} |
| `memoryTuning` | {'bool': 5022} |
| `otherPssKb` | {'int': 5022} |
| `processes` | {'int': 5022} |
| `pssFallbackProcesses` | {'int': 5022} |
| `pssShmemKb` | {'int': 5022} |
| `shmemKb` | {'int': 5022} |
| `systemdProcesses` | {'int': 5022} |
| `systemdPssKb` | {'int': 5022} |
| `tmpfsDevShmKb` | {'int': 5022} |
| `tmpfsOtherKb` | {'int': 5022} |
| `tmpfsRunKb` | {'int': 5022} |
| `tmpfsRunUserKb` | {'int': 5022} |
| `tmpfsTailnetKb` | {'int': 5022} |
| `tmpfsTotalUsedKb` | {'int': 5022} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5022} |
| `boundedLogPssKb` | {'int': 5022} |
| `boxNodeOtherPssKb` | {'int': 5022} |
| `boxSystemPssKb` | {'int': 5022} |
| `cookiePersistPssKb` | {'int': 5022} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5022} |
| `desktopOtherPssKb` | {'int': 5022} |
| `egressTunnelPssKb` | {'int': 5022} |
| `execDaemonPrimaryPssKb` | {'int': 5022} |
| `execDaemonWindowProcesses` | {'int': 5022} |
| `execDaemonWindowPssKb` | {'int': 5022} |
| `exitWatchPssKb` | {'int': 5022} |
| `kind` | {'str': 5022} |
| `memoryTuning` | {'bool': 5022} |
| `memoryWatchPssKb` | {'int': 5022} |
| `picomPssKb` | {'int': 5022} |
| `playwrightServerPssKb` | {'int': 5022} |
| `playwrightWorkerPssKb` | {'int': 5022} |
| `sandHostPssKb` | {'int': 5022} |
| `sessionSyncPssKb` | {'int': 5022} |
| `storeFusePssKb` | {'int': 5022} |
| `supervisorPssKb` | {'int': 5022} |
| `systemdJournaldPssKb` | {'int': 5022} |
| `systemdOtherPssKb` | {'int': 5022} |
| `trustAnchorsPssKb` | {'int': 5022} |
| `uaGovernorPssKb` | {'int': 5022} |
| `unrecognizedNodeProcesses` | {'int': 5022} |
| `unrecognizedNodePssKb` | {'int': 5022} |
| `unrecognizedOtherPssKb` | {'int': 5022} |
| `webBotAuthPssKb` | {'int': 5022} |
| `websockifyPssKb` | {'int': 5022} |
| `windowRouterPssKb` | {'int': 5022} |
| `x11vncPssKb` | {'int': 5022} |
| `xfcePanelPssKb` | {'int': 5022} |
| `xfwm4PssKb` | {'int': 5022} |
| `xvfbPssKb` | {'int': 5022} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1068} |
| `kind` | {'str': 1068} |
| `source` | {'str': 1068} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5022 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
