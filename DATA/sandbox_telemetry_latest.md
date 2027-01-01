# sandbox_telemetry_parse — 2027-01-01 08:58:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5962118 lines=8514
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3846 |
| `process_role_sample` | 3846 |
| `store_fuse_start` | 810 |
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
| `chromeBrowserPssKb` | {'int': 3846} |
| `chromeGpuPssKb` | {'int': 3846} |
| `chromeOtherPssKb` | {'int': 3846} |
| `chromeProcesses` | {'int': 3846} |
| `chromeProfiles` | {'int': 3846} |
| `chromeRendererMaxPssKb` | {'int': 3846} |
| `chromeRendererPssKb` | {'int': 3846} |
| `chromeRenderers` | {'int': 3846} |
| `chromeTabs` | {'int': 3846} |
| `chromeTabsProbedProfiles` | {'int': 3846} |
| `chromeUtilityPssKb` | {'int': 3846} |
| `desktopPssKb` | {'int': 3846} |
| `hostPssKb` | {'int': 3846} |
| `initMode` | {'str': 3846} |
| `kind` | {'str': 3846} |
| `memAvailableKb` | {'int': 3846} |
| `memTotalKb` | {'int': 3846} |
| `memoryTuning` | {'bool': 3846} |
| `otherPssKb` | {'int': 3846} |
| `processes` | {'int': 3846} |
| `pssFallbackProcesses` | {'int': 3846} |
| `pssShmemKb` | {'int': 3846} |
| `shmemKb` | {'int': 3846} |
| `systemdProcesses` | {'int': 3846} |
| `systemdPssKb` | {'int': 3846} |
| `tmpfsDevShmKb` | {'int': 3846} |
| `tmpfsOtherKb` | {'int': 3846} |
| `tmpfsRunKb` | {'int': 3846} |
| `tmpfsRunUserKb` | {'int': 3846} |
| `tmpfsTailnetKb` | {'int': 3846} |
| `tmpfsTotalUsedKb` | {'int': 3846} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3846} |
| `boundedLogPssKb` | {'int': 3846} |
| `boxNodeOtherPssKb` | {'int': 3846} |
| `boxSystemPssKb` | {'int': 3846} |
| `cookiePersistPssKb` | {'int': 3846} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3846} |
| `desktopOtherPssKb` | {'int': 3846} |
| `egressTunnelPssKb` | {'int': 3846} |
| `execDaemonPrimaryPssKb` | {'int': 3846} |
| `execDaemonWindowProcesses` | {'int': 3846} |
| `execDaemonWindowPssKb` | {'int': 3846} |
| `exitWatchPssKb` | {'int': 3846} |
| `kind` | {'str': 3846} |
| `memoryTuning` | {'bool': 3846} |
| `memoryWatchPssKb` | {'int': 3846} |
| `picomPssKb` | {'int': 3846} |
| `playwrightServerPssKb` | {'int': 3846} |
| `playwrightWorkerPssKb` | {'int': 3846} |
| `sandHostPssKb` | {'int': 3846} |
| `sessionSyncPssKb` | {'int': 3846} |
| `storeFusePssKb` | {'int': 3846} |
| `supervisorPssKb` | {'int': 3846} |
| `systemdJournaldPssKb` | {'int': 3846} |
| `systemdOtherPssKb` | {'int': 3846} |
| `trustAnchorsPssKb` | {'int': 3846} |
| `uaGovernorPssKb` | {'int': 3846} |
| `unrecognizedNodeProcesses` | {'int': 3846} |
| `unrecognizedNodePssKb` | {'int': 3846} |
| `unrecognizedOtherPssKb` | {'int': 3846} |
| `webBotAuthPssKb` | {'int': 3846} |
| `websockifyPssKb` | {'int': 3846} |
| `windowRouterPssKb` | {'int': 3846} |
| `x11vncPssKb` | {'int': 3846} |
| `xfcePanelPssKb` | {'int': 3846} |
| `xfwm4PssKb` | {'int': 3846} |
| `xvfbPssKb` | {'int': 3846} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 810} |
| `kind` | {'str': 810} |
| `source` | {'str': 810} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3846 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
