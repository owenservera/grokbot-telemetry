# sandbox_telemetry_parse — 2027-01-01 14:45:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6317594 lines=9028
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4075 |
| `process_role_sample` | 4075 |
| `store_fuse_start` | 866 |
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
| `chromeBrowserPssKb` | {'int': 4075} |
| `chromeGpuPssKb` | {'int': 4075} |
| `chromeOtherPssKb` | {'int': 4075} |
| `chromeProcesses` | {'int': 4075} |
| `chromeProfiles` | {'int': 4075} |
| `chromeRendererMaxPssKb` | {'int': 4075} |
| `chromeRendererPssKb` | {'int': 4075} |
| `chromeRenderers` | {'int': 4075} |
| `chromeTabs` | {'int': 4075} |
| `chromeTabsProbedProfiles` | {'int': 4075} |
| `chromeUtilityPssKb` | {'int': 4075} |
| `desktopPssKb` | {'int': 4075} |
| `hostPssKb` | {'int': 4075} |
| `initMode` | {'str': 4075} |
| `kind` | {'str': 4075} |
| `memAvailableKb` | {'int': 4075} |
| `memTotalKb` | {'int': 4075} |
| `memoryTuning` | {'bool': 4075} |
| `otherPssKb` | {'int': 4075} |
| `processes` | {'int': 4075} |
| `pssFallbackProcesses` | {'int': 4075} |
| `pssShmemKb` | {'int': 4075} |
| `shmemKb` | {'int': 4075} |
| `systemdProcesses` | {'int': 4075} |
| `systemdPssKb` | {'int': 4075} |
| `tmpfsDevShmKb` | {'int': 4075} |
| `tmpfsOtherKb` | {'int': 4075} |
| `tmpfsRunKb` | {'int': 4075} |
| `tmpfsRunUserKb` | {'int': 4075} |
| `tmpfsTailnetKb` | {'int': 4075} |
| `tmpfsTotalUsedKb` | {'int': 4075} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4075} |
| `boundedLogPssKb` | {'int': 4075} |
| `boxNodeOtherPssKb` | {'int': 4075} |
| `boxSystemPssKb` | {'int': 4075} |
| `cookiePersistPssKb` | {'int': 4075} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4075} |
| `desktopOtherPssKb` | {'int': 4075} |
| `egressTunnelPssKb` | {'int': 4075} |
| `execDaemonPrimaryPssKb` | {'int': 4075} |
| `execDaemonWindowProcesses` | {'int': 4075} |
| `execDaemonWindowPssKb` | {'int': 4075} |
| `exitWatchPssKb` | {'int': 4075} |
| `kind` | {'str': 4075} |
| `memoryTuning` | {'bool': 4075} |
| `memoryWatchPssKb` | {'int': 4075} |
| `picomPssKb` | {'int': 4075} |
| `playwrightServerPssKb` | {'int': 4075} |
| `playwrightWorkerPssKb` | {'int': 4075} |
| `sandHostPssKb` | {'int': 4075} |
| `sessionSyncPssKb` | {'int': 4075} |
| `storeFusePssKb` | {'int': 4075} |
| `supervisorPssKb` | {'int': 4075} |
| `systemdJournaldPssKb` | {'int': 4075} |
| `systemdOtherPssKb` | {'int': 4075} |
| `trustAnchorsPssKb` | {'int': 4075} |
| `uaGovernorPssKb` | {'int': 4075} |
| `unrecognizedNodeProcesses` | {'int': 4075} |
| `unrecognizedNodePssKb` | {'int': 4075} |
| `unrecognizedOtherPssKb` | {'int': 4075} |
| `webBotAuthPssKb` | {'int': 4075} |
| `websockifyPssKb` | {'int': 4075} |
| `windowRouterPssKb` | {'int': 4075} |
| `x11vncPssKb` | {'int': 4075} |
| `xfcePanelPssKb` | {'int': 4075} |
| `xfwm4PssKb` | {'int': 4075} |
| `xvfbPssKb` | {'int': 4075} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 866} |
| `kind` | {'str': 866} |
| `source` | {'str': 866} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4075 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
