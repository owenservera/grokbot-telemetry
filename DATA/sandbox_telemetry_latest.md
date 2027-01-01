# sandbox_telemetry_parse — 2027-01-01 20:19:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6679095 lines=9548
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4308 |
| `process_role_sample` | 4308 |
| `store_fuse_start` | 920 |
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
| `chromeBrowserPssKb` | {'int': 4308} |
| `chromeGpuPssKb` | {'int': 4308} |
| `chromeOtherPssKb` | {'int': 4308} |
| `chromeProcesses` | {'int': 4308} |
| `chromeProfiles` | {'int': 4308} |
| `chromeRendererMaxPssKb` | {'int': 4308} |
| `chromeRendererPssKb` | {'int': 4308} |
| `chromeRenderers` | {'int': 4308} |
| `chromeTabs` | {'int': 4308} |
| `chromeTabsProbedProfiles` | {'int': 4308} |
| `chromeUtilityPssKb` | {'int': 4308} |
| `desktopPssKb` | {'int': 4308} |
| `hostPssKb` | {'int': 4308} |
| `initMode` | {'str': 4308} |
| `kind` | {'str': 4308} |
| `memAvailableKb` | {'int': 4308} |
| `memTotalKb` | {'int': 4308} |
| `memoryTuning` | {'bool': 4308} |
| `otherPssKb` | {'int': 4308} |
| `processes` | {'int': 4308} |
| `pssFallbackProcesses` | {'int': 4308} |
| `pssShmemKb` | {'int': 4308} |
| `shmemKb` | {'int': 4308} |
| `systemdProcesses` | {'int': 4308} |
| `systemdPssKb` | {'int': 4308} |
| `tmpfsDevShmKb` | {'int': 4308} |
| `tmpfsOtherKb` | {'int': 4308} |
| `tmpfsRunKb` | {'int': 4308} |
| `tmpfsRunUserKb` | {'int': 4308} |
| `tmpfsTailnetKb` | {'int': 4308} |
| `tmpfsTotalUsedKb` | {'int': 4308} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4308} |
| `boundedLogPssKb` | {'int': 4308} |
| `boxNodeOtherPssKb` | {'int': 4308} |
| `boxSystemPssKb` | {'int': 4308} |
| `cookiePersistPssKb` | {'int': 4308} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4308} |
| `desktopOtherPssKb` | {'int': 4308} |
| `egressTunnelPssKb` | {'int': 4308} |
| `execDaemonPrimaryPssKb` | {'int': 4308} |
| `execDaemonWindowProcesses` | {'int': 4308} |
| `execDaemonWindowPssKb` | {'int': 4308} |
| `exitWatchPssKb` | {'int': 4308} |
| `kind` | {'str': 4308} |
| `memoryTuning` | {'bool': 4308} |
| `memoryWatchPssKb` | {'int': 4308} |
| `picomPssKb` | {'int': 4308} |
| `playwrightServerPssKb` | {'int': 4308} |
| `playwrightWorkerPssKb` | {'int': 4308} |
| `sandHostPssKb` | {'int': 4308} |
| `sessionSyncPssKb` | {'int': 4308} |
| `storeFusePssKb` | {'int': 4308} |
| `supervisorPssKb` | {'int': 4308} |
| `systemdJournaldPssKb` | {'int': 4308} |
| `systemdOtherPssKb` | {'int': 4308} |
| `trustAnchorsPssKb` | {'int': 4308} |
| `uaGovernorPssKb` | {'int': 4308} |
| `unrecognizedNodeProcesses` | {'int': 4308} |
| `unrecognizedNodePssKb` | {'int': 4308} |
| `unrecognizedOtherPssKb` | {'int': 4308} |
| `webBotAuthPssKb` | {'int': 4308} |
| `websockifyPssKb` | {'int': 4308} |
| `windowRouterPssKb` | {'int': 4308} |
| `x11vncPssKb` | {'int': 4308} |
| `xfcePanelPssKb` | {'int': 4308} |
| `xfwm4PssKb` | {'int': 4308} |
| `xvfbPssKb` | {'int': 4308} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 920} |
| `kind` | {'str': 920} |
| `source` | {'str': 920} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4308 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
