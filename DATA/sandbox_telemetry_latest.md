# sandbox_telemetry_parse — 2027-01-01 18:01:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6539247 lines=9344
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4218 |
| `process_role_sample` | 4218 |
| `store_fuse_start` | 896 |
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
| `chromeBrowserPssKb` | {'int': 4218} |
| `chromeGpuPssKb` | {'int': 4218} |
| `chromeOtherPssKb` | {'int': 4218} |
| `chromeProcesses` | {'int': 4218} |
| `chromeProfiles` | {'int': 4218} |
| `chromeRendererMaxPssKb` | {'int': 4218} |
| `chromeRendererPssKb` | {'int': 4218} |
| `chromeRenderers` | {'int': 4218} |
| `chromeTabs` | {'int': 4218} |
| `chromeTabsProbedProfiles` | {'int': 4218} |
| `chromeUtilityPssKb` | {'int': 4218} |
| `desktopPssKb` | {'int': 4218} |
| `hostPssKb` | {'int': 4218} |
| `initMode` | {'str': 4218} |
| `kind` | {'str': 4218} |
| `memAvailableKb` | {'int': 4218} |
| `memTotalKb` | {'int': 4218} |
| `memoryTuning` | {'bool': 4218} |
| `otherPssKb` | {'int': 4218} |
| `processes` | {'int': 4218} |
| `pssFallbackProcesses` | {'int': 4218} |
| `pssShmemKb` | {'int': 4218} |
| `shmemKb` | {'int': 4218} |
| `systemdProcesses` | {'int': 4218} |
| `systemdPssKb` | {'int': 4218} |
| `tmpfsDevShmKb` | {'int': 4218} |
| `tmpfsOtherKb` | {'int': 4218} |
| `tmpfsRunKb` | {'int': 4218} |
| `tmpfsRunUserKb` | {'int': 4218} |
| `tmpfsTailnetKb` | {'int': 4218} |
| `tmpfsTotalUsedKb` | {'int': 4218} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4218} |
| `boundedLogPssKb` | {'int': 4218} |
| `boxNodeOtherPssKb` | {'int': 4218} |
| `boxSystemPssKb` | {'int': 4218} |
| `cookiePersistPssKb` | {'int': 4218} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4218} |
| `desktopOtherPssKb` | {'int': 4218} |
| `egressTunnelPssKb` | {'int': 4218} |
| `execDaemonPrimaryPssKb` | {'int': 4218} |
| `execDaemonWindowProcesses` | {'int': 4218} |
| `execDaemonWindowPssKb` | {'int': 4218} |
| `exitWatchPssKb` | {'int': 4218} |
| `kind` | {'str': 4218} |
| `memoryTuning` | {'bool': 4218} |
| `memoryWatchPssKb` | {'int': 4218} |
| `picomPssKb` | {'int': 4218} |
| `playwrightServerPssKb` | {'int': 4218} |
| `playwrightWorkerPssKb` | {'int': 4218} |
| `sandHostPssKb` | {'int': 4218} |
| `sessionSyncPssKb` | {'int': 4218} |
| `storeFusePssKb` | {'int': 4218} |
| `supervisorPssKb` | {'int': 4218} |
| `systemdJournaldPssKb` | {'int': 4218} |
| `systemdOtherPssKb` | {'int': 4218} |
| `trustAnchorsPssKb` | {'int': 4218} |
| `uaGovernorPssKb` | {'int': 4218} |
| `unrecognizedNodeProcesses` | {'int': 4218} |
| `unrecognizedNodePssKb` | {'int': 4218} |
| `unrecognizedOtherPssKb` | {'int': 4218} |
| `webBotAuthPssKb` | {'int': 4218} |
| `websockifyPssKb` | {'int': 4218} |
| `windowRouterPssKb` | {'int': 4218} |
| `x11vncPssKb` | {'int': 4218} |
| `xfcePanelPssKb` | {'int': 4218} |
| `xfwm4PssKb` | {'int': 4218} |
| `xvfbPssKb` | {'int': 4218} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 896} |
| `kind` | {'str': 896} |
| `source` | {'str': 896} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4218 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
