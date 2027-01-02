# sandbox_telemetry_parse — 2027-01-02 02:31:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7094011 lines=10134
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4576 |
| `process_role_sample` | 4576 |
| `store_fuse_start` | 970 |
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
| `chromeBrowserPssKb` | {'int': 4576} |
| `chromeGpuPssKb` | {'int': 4576} |
| `chromeOtherPssKb` | {'int': 4576} |
| `chromeProcesses` | {'int': 4576} |
| `chromeProfiles` | {'int': 4576} |
| `chromeRendererMaxPssKb` | {'int': 4576} |
| `chromeRendererPssKb` | {'int': 4576} |
| `chromeRenderers` | {'int': 4576} |
| `chromeTabs` | {'int': 4576} |
| `chromeTabsProbedProfiles` | {'int': 4576} |
| `chromeUtilityPssKb` | {'int': 4576} |
| `desktopPssKb` | {'int': 4576} |
| `hostPssKb` | {'int': 4576} |
| `initMode` | {'str': 4576} |
| `kind` | {'str': 4576} |
| `memAvailableKb` | {'int': 4576} |
| `memTotalKb` | {'int': 4576} |
| `memoryTuning` | {'bool': 4576} |
| `otherPssKb` | {'int': 4576} |
| `processes` | {'int': 4576} |
| `pssFallbackProcesses` | {'int': 4576} |
| `pssShmemKb` | {'int': 4576} |
| `shmemKb` | {'int': 4576} |
| `systemdProcesses` | {'int': 4576} |
| `systemdPssKb` | {'int': 4576} |
| `tmpfsDevShmKb` | {'int': 4576} |
| `tmpfsOtherKb` | {'int': 4576} |
| `tmpfsRunKb` | {'int': 4576} |
| `tmpfsRunUserKb` | {'int': 4576} |
| `tmpfsTailnetKb` | {'int': 4576} |
| `tmpfsTotalUsedKb` | {'int': 4576} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4576} |
| `boundedLogPssKb` | {'int': 4576} |
| `boxNodeOtherPssKb` | {'int': 4576} |
| `boxSystemPssKb` | {'int': 4576} |
| `cookiePersistPssKb` | {'int': 4576} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4576} |
| `desktopOtherPssKb` | {'int': 4576} |
| `egressTunnelPssKb` | {'int': 4576} |
| `execDaemonPrimaryPssKb` | {'int': 4576} |
| `execDaemonWindowProcesses` | {'int': 4576} |
| `execDaemonWindowPssKb` | {'int': 4576} |
| `exitWatchPssKb` | {'int': 4576} |
| `kind` | {'str': 4576} |
| `memoryTuning` | {'bool': 4576} |
| `memoryWatchPssKb` | {'int': 4576} |
| `picomPssKb` | {'int': 4576} |
| `playwrightServerPssKb` | {'int': 4576} |
| `playwrightWorkerPssKb` | {'int': 4576} |
| `sandHostPssKb` | {'int': 4576} |
| `sessionSyncPssKb` | {'int': 4576} |
| `storeFusePssKb` | {'int': 4576} |
| `supervisorPssKb` | {'int': 4576} |
| `systemdJournaldPssKb` | {'int': 4576} |
| `systemdOtherPssKb` | {'int': 4576} |
| `trustAnchorsPssKb` | {'int': 4576} |
| `uaGovernorPssKb` | {'int': 4576} |
| `unrecognizedNodeProcesses` | {'int': 4576} |
| `unrecognizedNodePssKb` | {'int': 4576} |
| `unrecognizedOtherPssKb` | {'int': 4576} |
| `webBotAuthPssKb` | {'int': 4576} |
| `websockifyPssKb` | {'int': 4576} |
| `windowRouterPssKb` | {'int': 4576} |
| `x11vncPssKb` | {'int': 4576} |
| `xfcePanelPssKb` | {'int': 4576} |
| `xfwm4PssKb` | {'int': 4576} |
| `xvfbPssKb` | {'int': 4576} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 970} |
| `kind` | {'str': 970} |
| `source` | {'str': 970} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4576 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
