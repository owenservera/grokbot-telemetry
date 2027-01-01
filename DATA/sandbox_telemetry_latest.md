# sandbox_telemetry_parse — 2027-01-02 00:39:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6953356 lines=9938
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4485 |
| `process_role_sample` | 4485 |
| `store_fuse_start` | 956 |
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
| `chromeBrowserPssKb` | {'int': 4485} |
| `chromeGpuPssKb` | {'int': 4485} |
| `chromeOtherPssKb` | {'int': 4485} |
| `chromeProcesses` | {'int': 4485} |
| `chromeProfiles` | {'int': 4485} |
| `chromeRendererMaxPssKb` | {'int': 4485} |
| `chromeRendererPssKb` | {'int': 4485} |
| `chromeRenderers` | {'int': 4485} |
| `chromeTabs` | {'int': 4485} |
| `chromeTabsProbedProfiles` | {'int': 4485} |
| `chromeUtilityPssKb` | {'int': 4485} |
| `desktopPssKb` | {'int': 4485} |
| `hostPssKb` | {'int': 4485} |
| `initMode` | {'str': 4485} |
| `kind` | {'str': 4485} |
| `memAvailableKb` | {'int': 4485} |
| `memTotalKb` | {'int': 4485} |
| `memoryTuning` | {'bool': 4485} |
| `otherPssKb` | {'int': 4485} |
| `processes` | {'int': 4485} |
| `pssFallbackProcesses` | {'int': 4485} |
| `pssShmemKb` | {'int': 4485} |
| `shmemKb` | {'int': 4485} |
| `systemdProcesses` | {'int': 4485} |
| `systemdPssKb` | {'int': 4485} |
| `tmpfsDevShmKb` | {'int': 4485} |
| `tmpfsOtherKb` | {'int': 4485} |
| `tmpfsRunKb` | {'int': 4485} |
| `tmpfsRunUserKb` | {'int': 4485} |
| `tmpfsTailnetKb` | {'int': 4485} |
| `tmpfsTotalUsedKb` | {'int': 4485} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4485} |
| `boundedLogPssKb` | {'int': 4485} |
| `boxNodeOtherPssKb` | {'int': 4485} |
| `boxSystemPssKb` | {'int': 4485} |
| `cookiePersistPssKb` | {'int': 4485} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4485} |
| `desktopOtherPssKb` | {'int': 4485} |
| `egressTunnelPssKb` | {'int': 4485} |
| `execDaemonPrimaryPssKb` | {'int': 4485} |
| `execDaemonWindowProcesses` | {'int': 4485} |
| `execDaemonWindowPssKb` | {'int': 4485} |
| `exitWatchPssKb` | {'int': 4485} |
| `kind` | {'str': 4485} |
| `memoryTuning` | {'bool': 4485} |
| `memoryWatchPssKb` | {'int': 4485} |
| `picomPssKb` | {'int': 4485} |
| `playwrightServerPssKb` | {'int': 4485} |
| `playwrightWorkerPssKb` | {'int': 4485} |
| `sandHostPssKb` | {'int': 4485} |
| `sessionSyncPssKb` | {'int': 4485} |
| `storeFusePssKb` | {'int': 4485} |
| `supervisorPssKb` | {'int': 4485} |
| `systemdJournaldPssKb` | {'int': 4485} |
| `systemdOtherPssKb` | {'int': 4485} |
| `trustAnchorsPssKb` | {'int': 4485} |
| `uaGovernorPssKb` | {'int': 4485} |
| `unrecognizedNodeProcesses` | {'int': 4485} |
| `unrecognizedNodePssKb` | {'int': 4485} |
| `unrecognizedOtherPssKb` | {'int': 4485} |
| `webBotAuthPssKb` | {'int': 4485} |
| `websockifyPssKb` | {'int': 4485} |
| `windowRouterPssKb` | {'int': 4485} |
| `x11vncPssKb` | {'int': 4485} |
| `xfcePanelPssKb` | {'int': 4485} |
| `xfwm4PssKb` | {'int': 4485} |
| `xvfbPssKb` | {'int': 4485} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 956} |
| `kind` | {'str': 956} |
| `source` | {'str': 956} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4485 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
