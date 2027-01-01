# sandbox_telemetry_parse — 2027-01-01 17:35:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6515869 lines=9309
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4203 |
| `process_role_sample` | 4203 |
| `store_fuse_start` | 891 |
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
| `chromeBrowserPssKb` | {'int': 4203} |
| `chromeGpuPssKb` | {'int': 4203} |
| `chromeOtherPssKb` | {'int': 4203} |
| `chromeProcesses` | {'int': 4203} |
| `chromeProfiles` | {'int': 4203} |
| `chromeRendererMaxPssKb` | {'int': 4203} |
| `chromeRendererPssKb` | {'int': 4203} |
| `chromeRenderers` | {'int': 4203} |
| `chromeTabs` | {'int': 4203} |
| `chromeTabsProbedProfiles` | {'int': 4203} |
| `chromeUtilityPssKb` | {'int': 4203} |
| `desktopPssKb` | {'int': 4203} |
| `hostPssKb` | {'int': 4203} |
| `initMode` | {'str': 4203} |
| `kind` | {'str': 4203} |
| `memAvailableKb` | {'int': 4203} |
| `memTotalKb` | {'int': 4203} |
| `memoryTuning` | {'bool': 4203} |
| `otherPssKb` | {'int': 4203} |
| `processes` | {'int': 4203} |
| `pssFallbackProcesses` | {'int': 4203} |
| `pssShmemKb` | {'int': 4203} |
| `shmemKb` | {'int': 4203} |
| `systemdProcesses` | {'int': 4203} |
| `systemdPssKb` | {'int': 4203} |
| `tmpfsDevShmKb` | {'int': 4203} |
| `tmpfsOtherKb` | {'int': 4203} |
| `tmpfsRunKb` | {'int': 4203} |
| `tmpfsRunUserKb` | {'int': 4203} |
| `tmpfsTailnetKb` | {'int': 4203} |
| `tmpfsTotalUsedKb` | {'int': 4203} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4203} |
| `boundedLogPssKb` | {'int': 4203} |
| `boxNodeOtherPssKb` | {'int': 4203} |
| `boxSystemPssKb` | {'int': 4203} |
| `cookiePersistPssKb` | {'int': 4203} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4203} |
| `desktopOtherPssKb` | {'int': 4203} |
| `egressTunnelPssKb` | {'int': 4203} |
| `execDaemonPrimaryPssKb` | {'int': 4203} |
| `execDaemonWindowProcesses` | {'int': 4203} |
| `execDaemonWindowPssKb` | {'int': 4203} |
| `exitWatchPssKb` | {'int': 4203} |
| `kind` | {'str': 4203} |
| `memoryTuning` | {'bool': 4203} |
| `memoryWatchPssKb` | {'int': 4203} |
| `picomPssKb` | {'int': 4203} |
| `playwrightServerPssKb` | {'int': 4203} |
| `playwrightWorkerPssKb` | {'int': 4203} |
| `sandHostPssKb` | {'int': 4203} |
| `sessionSyncPssKb` | {'int': 4203} |
| `storeFusePssKb` | {'int': 4203} |
| `supervisorPssKb` | {'int': 4203} |
| `systemdJournaldPssKb` | {'int': 4203} |
| `systemdOtherPssKb` | {'int': 4203} |
| `trustAnchorsPssKb` | {'int': 4203} |
| `uaGovernorPssKb` | {'int': 4203} |
| `unrecognizedNodeProcesses` | {'int': 4203} |
| `unrecognizedNodePssKb` | {'int': 4203} |
| `unrecognizedOtherPssKb` | {'int': 4203} |
| `webBotAuthPssKb` | {'int': 4203} |
| `websockifyPssKb` | {'int': 4203} |
| `windowRouterPssKb` | {'int': 4203} |
| `x11vncPssKb` | {'int': 4203} |
| `xfcePanelPssKb` | {'int': 4203} |
| `xfwm4PssKb` | {'int': 4203} |
| `xvfbPssKb` | {'int': 4203} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 891} |
| `kind` | {'str': 891} |
| `source` | {'str': 891} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4203 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
