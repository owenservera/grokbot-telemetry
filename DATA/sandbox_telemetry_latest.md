# sandbox_telemetry_parse — 2027-01-01 00:20:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5407820 lines=7712
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3489 |
| `process_role_sample` | 3489 |
| `store_fuse_start` | 722 |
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
| `chromeBrowserPssKb` | {'int': 3489} |
| `chromeGpuPssKb` | {'int': 3489} |
| `chromeOtherPssKb` | {'int': 3489} |
| `chromeProcesses` | {'int': 3489} |
| `chromeProfiles` | {'int': 3489} |
| `chromeRendererMaxPssKb` | {'int': 3489} |
| `chromeRendererPssKb` | {'int': 3489} |
| `chromeRenderers` | {'int': 3489} |
| `chromeTabs` | {'int': 3489} |
| `chromeTabsProbedProfiles` | {'int': 3489} |
| `chromeUtilityPssKb` | {'int': 3489} |
| `desktopPssKb` | {'int': 3489} |
| `hostPssKb` | {'int': 3489} |
| `initMode` | {'str': 3489} |
| `kind` | {'str': 3489} |
| `memAvailableKb` | {'int': 3489} |
| `memTotalKb` | {'int': 3489} |
| `memoryTuning` | {'bool': 3489} |
| `otherPssKb` | {'int': 3489} |
| `processes` | {'int': 3489} |
| `pssFallbackProcesses` | {'int': 3489} |
| `pssShmemKb` | {'int': 3489} |
| `shmemKb` | {'int': 3489} |
| `systemdProcesses` | {'int': 3489} |
| `systemdPssKb` | {'int': 3489} |
| `tmpfsDevShmKb` | {'int': 3489} |
| `tmpfsOtherKb` | {'int': 3489} |
| `tmpfsRunKb` | {'int': 3489} |
| `tmpfsRunUserKb` | {'int': 3489} |
| `tmpfsTailnetKb` | {'int': 3489} |
| `tmpfsTotalUsedKb` | {'int': 3489} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3489} |
| `boundedLogPssKb` | {'int': 3489} |
| `boxNodeOtherPssKb` | {'int': 3489} |
| `boxSystemPssKb` | {'int': 3489} |
| `cookiePersistPssKb` | {'int': 3489} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3489} |
| `desktopOtherPssKb` | {'int': 3489} |
| `egressTunnelPssKb` | {'int': 3489} |
| `execDaemonPrimaryPssKb` | {'int': 3489} |
| `execDaemonWindowProcesses` | {'int': 3489} |
| `execDaemonWindowPssKb` | {'int': 3489} |
| `exitWatchPssKb` | {'int': 3489} |
| `kind` | {'str': 3489} |
| `memoryTuning` | {'bool': 3489} |
| `memoryWatchPssKb` | {'int': 3489} |
| `picomPssKb` | {'int': 3489} |
| `playwrightServerPssKb` | {'int': 3489} |
| `playwrightWorkerPssKb` | {'int': 3489} |
| `sandHostPssKb` | {'int': 3489} |
| `sessionSyncPssKb` | {'int': 3489} |
| `storeFusePssKb` | {'int': 3489} |
| `supervisorPssKb` | {'int': 3489} |
| `systemdJournaldPssKb` | {'int': 3489} |
| `systemdOtherPssKb` | {'int': 3489} |
| `trustAnchorsPssKb` | {'int': 3489} |
| `uaGovernorPssKb` | {'int': 3489} |
| `unrecognizedNodeProcesses` | {'int': 3489} |
| `unrecognizedNodePssKb` | {'int': 3489} |
| `unrecognizedOtherPssKb` | {'int': 3489} |
| `webBotAuthPssKb` | {'int': 3489} |
| `websockifyPssKb` | {'int': 3489} |
| `windowRouterPssKb` | {'int': 3489} |
| `x11vncPssKb` | {'int': 3489} |
| `xfcePanelPssKb` | {'int': 3489} |
| `xfwm4PssKb` | {'int': 3489} |
| `xvfbPssKb` | {'int': 3489} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 722} |
| `kind` | {'str': 722} |
| `source` | {'str': 722} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3489 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
