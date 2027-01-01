# sandbox_telemetry_parse — 2027-01-01 20:14:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6671350 lines=9537
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4303 |
| `process_role_sample` | 4303 |
| `store_fuse_start` | 919 |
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
| `chromeBrowserPssKb` | {'int': 4303} |
| `chromeGpuPssKb` | {'int': 4303} |
| `chromeOtherPssKb` | {'int': 4303} |
| `chromeProcesses` | {'int': 4303} |
| `chromeProfiles` | {'int': 4303} |
| `chromeRendererMaxPssKb` | {'int': 4303} |
| `chromeRendererPssKb` | {'int': 4303} |
| `chromeRenderers` | {'int': 4303} |
| `chromeTabs` | {'int': 4303} |
| `chromeTabsProbedProfiles` | {'int': 4303} |
| `chromeUtilityPssKb` | {'int': 4303} |
| `desktopPssKb` | {'int': 4303} |
| `hostPssKb` | {'int': 4303} |
| `initMode` | {'str': 4303} |
| `kind` | {'str': 4303} |
| `memAvailableKb` | {'int': 4303} |
| `memTotalKb` | {'int': 4303} |
| `memoryTuning` | {'bool': 4303} |
| `otherPssKb` | {'int': 4303} |
| `processes` | {'int': 4303} |
| `pssFallbackProcesses` | {'int': 4303} |
| `pssShmemKb` | {'int': 4303} |
| `shmemKb` | {'int': 4303} |
| `systemdProcesses` | {'int': 4303} |
| `systemdPssKb` | {'int': 4303} |
| `tmpfsDevShmKb` | {'int': 4303} |
| `tmpfsOtherKb` | {'int': 4303} |
| `tmpfsRunKb` | {'int': 4303} |
| `tmpfsRunUserKb` | {'int': 4303} |
| `tmpfsTailnetKb` | {'int': 4303} |
| `tmpfsTotalUsedKb` | {'int': 4303} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4303} |
| `boundedLogPssKb` | {'int': 4303} |
| `boxNodeOtherPssKb` | {'int': 4303} |
| `boxSystemPssKb` | {'int': 4303} |
| `cookiePersistPssKb` | {'int': 4303} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4303} |
| `desktopOtherPssKb` | {'int': 4303} |
| `egressTunnelPssKb` | {'int': 4303} |
| `execDaemonPrimaryPssKb` | {'int': 4303} |
| `execDaemonWindowProcesses` | {'int': 4303} |
| `execDaemonWindowPssKb` | {'int': 4303} |
| `exitWatchPssKb` | {'int': 4303} |
| `kind` | {'str': 4303} |
| `memoryTuning` | {'bool': 4303} |
| `memoryWatchPssKb` | {'int': 4303} |
| `picomPssKb` | {'int': 4303} |
| `playwrightServerPssKb` | {'int': 4303} |
| `playwrightWorkerPssKb` | {'int': 4303} |
| `sandHostPssKb` | {'int': 4303} |
| `sessionSyncPssKb` | {'int': 4303} |
| `storeFusePssKb` | {'int': 4303} |
| `supervisorPssKb` | {'int': 4303} |
| `systemdJournaldPssKb` | {'int': 4303} |
| `systemdOtherPssKb` | {'int': 4303} |
| `trustAnchorsPssKb` | {'int': 4303} |
| `uaGovernorPssKb` | {'int': 4303} |
| `unrecognizedNodeProcesses` | {'int': 4303} |
| `unrecognizedNodePssKb` | {'int': 4303} |
| `unrecognizedOtherPssKb` | {'int': 4303} |
| `webBotAuthPssKb` | {'int': 4303} |
| `websockifyPssKb` | {'int': 4303} |
| `windowRouterPssKb` | {'int': 4303} |
| `x11vncPssKb` | {'int': 4303} |
| `xfcePanelPssKb` | {'int': 4303} |
| `xfwm4PssKb` | {'int': 4303} |
| `xvfbPssKb` | {'int': 4303} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 919} |
| `kind` | {'str': 919} |
| `source` | {'str': 919} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4303 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
