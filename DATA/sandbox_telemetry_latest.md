# sandbox_telemetry_parse — 2027-01-01 18:55:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6587609 lines=9417
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4249 |
| `process_role_sample` | 4249 |
| `store_fuse_start` | 907 |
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
| `chromeBrowserPssKb` | {'int': 4249} |
| `chromeGpuPssKb` | {'int': 4249} |
| `chromeOtherPssKb` | {'int': 4249} |
| `chromeProcesses` | {'int': 4249} |
| `chromeProfiles` | {'int': 4249} |
| `chromeRendererMaxPssKb` | {'int': 4249} |
| `chromeRendererPssKb` | {'int': 4249} |
| `chromeRenderers` | {'int': 4249} |
| `chromeTabs` | {'int': 4249} |
| `chromeTabsProbedProfiles` | {'int': 4249} |
| `chromeUtilityPssKb` | {'int': 4249} |
| `desktopPssKb` | {'int': 4249} |
| `hostPssKb` | {'int': 4249} |
| `initMode` | {'str': 4249} |
| `kind` | {'str': 4249} |
| `memAvailableKb` | {'int': 4249} |
| `memTotalKb` | {'int': 4249} |
| `memoryTuning` | {'bool': 4249} |
| `otherPssKb` | {'int': 4249} |
| `processes` | {'int': 4249} |
| `pssFallbackProcesses` | {'int': 4249} |
| `pssShmemKb` | {'int': 4249} |
| `shmemKb` | {'int': 4249} |
| `systemdProcesses` | {'int': 4249} |
| `systemdPssKb` | {'int': 4249} |
| `tmpfsDevShmKb` | {'int': 4249} |
| `tmpfsOtherKb` | {'int': 4249} |
| `tmpfsRunKb` | {'int': 4249} |
| `tmpfsRunUserKb` | {'int': 4249} |
| `tmpfsTailnetKb` | {'int': 4249} |
| `tmpfsTotalUsedKb` | {'int': 4249} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4249} |
| `boundedLogPssKb` | {'int': 4249} |
| `boxNodeOtherPssKb` | {'int': 4249} |
| `boxSystemPssKb` | {'int': 4249} |
| `cookiePersistPssKb` | {'int': 4249} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4249} |
| `desktopOtherPssKb` | {'int': 4249} |
| `egressTunnelPssKb` | {'int': 4249} |
| `execDaemonPrimaryPssKb` | {'int': 4249} |
| `execDaemonWindowProcesses` | {'int': 4249} |
| `execDaemonWindowPssKb` | {'int': 4249} |
| `exitWatchPssKb` | {'int': 4249} |
| `kind` | {'str': 4249} |
| `memoryTuning` | {'bool': 4249} |
| `memoryWatchPssKb` | {'int': 4249} |
| `picomPssKb` | {'int': 4249} |
| `playwrightServerPssKb` | {'int': 4249} |
| `playwrightWorkerPssKb` | {'int': 4249} |
| `sandHostPssKb` | {'int': 4249} |
| `sessionSyncPssKb` | {'int': 4249} |
| `storeFusePssKb` | {'int': 4249} |
| `supervisorPssKb` | {'int': 4249} |
| `systemdJournaldPssKb` | {'int': 4249} |
| `systemdOtherPssKb` | {'int': 4249} |
| `trustAnchorsPssKb` | {'int': 4249} |
| `uaGovernorPssKb` | {'int': 4249} |
| `unrecognizedNodeProcesses` | {'int': 4249} |
| `unrecognizedNodePssKb` | {'int': 4249} |
| `unrecognizedOtherPssKb` | {'int': 4249} |
| `webBotAuthPssKb` | {'int': 4249} |
| `websockifyPssKb` | {'int': 4249} |
| `windowRouterPssKb` | {'int': 4249} |
| `x11vncPssKb` | {'int': 4249} |
| `xfcePanelPssKb` | {'int': 4249} |
| `xfwm4PssKb` | {'int': 4249} |
| `xvfbPssKb` | {'int': 4249} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 907} |
| `kind` | {'str': 907} |
| `source` | {'str': 907} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4249 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
