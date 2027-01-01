# sandbox_telemetry_parse — 2027-01-01 08:14:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5917046 lines=8448
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3817 |
| `process_role_sample` | 3817 |
| `store_fuse_start` | 802 |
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
| `chromeBrowserPssKb` | {'int': 3817} |
| `chromeGpuPssKb` | {'int': 3817} |
| `chromeOtherPssKb` | {'int': 3817} |
| `chromeProcesses` | {'int': 3817} |
| `chromeProfiles` | {'int': 3817} |
| `chromeRendererMaxPssKb` | {'int': 3817} |
| `chromeRendererPssKb` | {'int': 3817} |
| `chromeRenderers` | {'int': 3817} |
| `chromeTabs` | {'int': 3817} |
| `chromeTabsProbedProfiles` | {'int': 3817} |
| `chromeUtilityPssKb` | {'int': 3817} |
| `desktopPssKb` | {'int': 3817} |
| `hostPssKb` | {'int': 3817} |
| `initMode` | {'str': 3817} |
| `kind` | {'str': 3817} |
| `memAvailableKb` | {'int': 3817} |
| `memTotalKb` | {'int': 3817} |
| `memoryTuning` | {'bool': 3817} |
| `otherPssKb` | {'int': 3817} |
| `processes` | {'int': 3817} |
| `pssFallbackProcesses` | {'int': 3817} |
| `pssShmemKb` | {'int': 3817} |
| `shmemKb` | {'int': 3817} |
| `systemdProcesses` | {'int': 3817} |
| `systemdPssKb` | {'int': 3817} |
| `tmpfsDevShmKb` | {'int': 3817} |
| `tmpfsOtherKb` | {'int': 3817} |
| `tmpfsRunKb` | {'int': 3817} |
| `tmpfsRunUserKb` | {'int': 3817} |
| `tmpfsTailnetKb` | {'int': 3817} |
| `tmpfsTotalUsedKb` | {'int': 3817} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3817} |
| `boundedLogPssKb` | {'int': 3817} |
| `boxNodeOtherPssKb` | {'int': 3817} |
| `boxSystemPssKb` | {'int': 3817} |
| `cookiePersistPssKb` | {'int': 3817} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3817} |
| `desktopOtherPssKb` | {'int': 3817} |
| `egressTunnelPssKb` | {'int': 3817} |
| `execDaemonPrimaryPssKb` | {'int': 3817} |
| `execDaemonWindowProcesses` | {'int': 3817} |
| `execDaemonWindowPssKb` | {'int': 3817} |
| `exitWatchPssKb` | {'int': 3817} |
| `kind` | {'str': 3817} |
| `memoryTuning` | {'bool': 3817} |
| `memoryWatchPssKb` | {'int': 3817} |
| `picomPssKb` | {'int': 3817} |
| `playwrightServerPssKb` | {'int': 3817} |
| `playwrightWorkerPssKb` | {'int': 3817} |
| `sandHostPssKb` | {'int': 3817} |
| `sessionSyncPssKb` | {'int': 3817} |
| `storeFusePssKb` | {'int': 3817} |
| `supervisorPssKb` | {'int': 3817} |
| `systemdJournaldPssKb` | {'int': 3817} |
| `systemdOtherPssKb` | {'int': 3817} |
| `trustAnchorsPssKb` | {'int': 3817} |
| `uaGovernorPssKb` | {'int': 3817} |
| `unrecognizedNodeProcesses` | {'int': 3817} |
| `unrecognizedNodePssKb` | {'int': 3817} |
| `unrecognizedOtherPssKb` | {'int': 3817} |
| `webBotAuthPssKb` | {'int': 3817} |
| `websockifyPssKb` | {'int': 3817} |
| `windowRouterPssKb` | {'int': 3817} |
| `x11vncPssKb` | {'int': 3817} |
| `xfcePanelPssKb` | {'int': 3817} |
| `xfwm4PssKb` | {'int': 3817} |
| `xvfbPssKb` | {'int': 3817} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 802} |
| `kind` | {'str': 802} |
| `source` | {'str': 802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3817 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
