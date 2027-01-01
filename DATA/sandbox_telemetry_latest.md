# sandbox_telemetry_parse — 2027-01-01 20:57:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6717895 lines=9604
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4333 |
| `process_role_sample` | 4333 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4333} |
| `chromeGpuPssKb` | {'int': 4333} |
| `chromeOtherPssKb` | {'int': 4333} |
| `chromeProcesses` | {'int': 4333} |
| `chromeProfiles` | {'int': 4333} |
| `chromeRendererMaxPssKb` | {'int': 4333} |
| `chromeRendererPssKb` | {'int': 4333} |
| `chromeRenderers` | {'int': 4333} |
| `chromeTabs` | {'int': 4333} |
| `chromeTabsProbedProfiles` | {'int': 4333} |
| `chromeUtilityPssKb` | {'int': 4333} |
| `desktopPssKb` | {'int': 4333} |
| `hostPssKb` | {'int': 4333} |
| `initMode` | {'str': 4333} |
| `kind` | {'str': 4333} |
| `memAvailableKb` | {'int': 4333} |
| `memTotalKb` | {'int': 4333} |
| `memoryTuning` | {'bool': 4333} |
| `otherPssKb` | {'int': 4333} |
| `processes` | {'int': 4333} |
| `pssFallbackProcesses` | {'int': 4333} |
| `pssShmemKb` | {'int': 4333} |
| `shmemKb` | {'int': 4333} |
| `systemdProcesses` | {'int': 4333} |
| `systemdPssKb` | {'int': 4333} |
| `tmpfsDevShmKb` | {'int': 4333} |
| `tmpfsOtherKb` | {'int': 4333} |
| `tmpfsRunKb` | {'int': 4333} |
| `tmpfsRunUserKb` | {'int': 4333} |
| `tmpfsTailnetKb` | {'int': 4333} |
| `tmpfsTotalUsedKb` | {'int': 4333} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4333} |
| `boundedLogPssKb` | {'int': 4333} |
| `boxNodeOtherPssKb` | {'int': 4333} |
| `boxSystemPssKb` | {'int': 4333} |
| `cookiePersistPssKb` | {'int': 4333} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4333} |
| `desktopOtherPssKb` | {'int': 4333} |
| `egressTunnelPssKb` | {'int': 4333} |
| `execDaemonPrimaryPssKb` | {'int': 4333} |
| `execDaemonWindowProcesses` | {'int': 4333} |
| `execDaemonWindowPssKb` | {'int': 4333} |
| `exitWatchPssKb` | {'int': 4333} |
| `kind` | {'str': 4333} |
| `memoryTuning` | {'bool': 4333} |
| `memoryWatchPssKb` | {'int': 4333} |
| `picomPssKb` | {'int': 4333} |
| `playwrightServerPssKb` | {'int': 4333} |
| `playwrightWorkerPssKb` | {'int': 4333} |
| `sandHostPssKb` | {'int': 4333} |
| `sessionSyncPssKb` | {'int': 4333} |
| `storeFusePssKb` | {'int': 4333} |
| `supervisorPssKb` | {'int': 4333} |
| `systemdJournaldPssKb` | {'int': 4333} |
| `systemdOtherPssKb` | {'int': 4333} |
| `trustAnchorsPssKb` | {'int': 4333} |
| `uaGovernorPssKb` | {'int': 4333} |
| `unrecognizedNodeProcesses` | {'int': 4333} |
| `unrecognizedNodePssKb` | {'int': 4333} |
| `unrecognizedOtherPssKb` | {'int': 4333} |
| `webBotAuthPssKb` | {'int': 4333} |
| `websockifyPssKb` | {'int': 4333} |
| `windowRouterPssKb` | {'int': 4333} |
| `x11vncPssKb` | {'int': 4333} |
| `xfcePanelPssKb` | {'int': 4333} |
| `xfwm4PssKb` | {'int': 4333} |
| `xvfbPssKb` | {'int': 4333} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4333 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
