# sandbox_telemetry_parse — 2027-01-02 10:42:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7621171 lines=10887
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4916 |
| `process_role_sample` | 4916 |
| `store_fuse_start` | 1043 |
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
| `chromeBrowserPssKb` | {'int': 4916} |
| `chromeGpuPssKb` | {'int': 4916} |
| `chromeOtherPssKb` | {'int': 4916} |
| `chromeProcesses` | {'int': 4916} |
| `chromeProfiles` | {'int': 4916} |
| `chromeRendererMaxPssKb` | {'int': 4916} |
| `chromeRendererPssKb` | {'int': 4916} |
| `chromeRenderers` | {'int': 4916} |
| `chromeTabs` | {'int': 4916} |
| `chromeTabsProbedProfiles` | {'int': 4916} |
| `chromeUtilityPssKb` | {'int': 4916} |
| `desktopPssKb` | {'int': 4916} |
| `hostPssKb` | {'int': 4916} |
| `initMode` | {'str': 4916} |
| `kind` | {'str': 4916} |
| `memAvailableKb` | {'int': 4916} |
| `memTotalKb` | {'int': 4916} |
| `memoryTuning` | {'bool': 4916} |
| `otherPssKb` | {'int': 4916} |
| `processes` | {'int': 4916} |
| `pssFallbackProcesses` | {'int': 4916} |
| `pssShmemKb` | {'int': 4916} |
| `shmemKb` | {'int': 4916} |
| `systemdProcesses` | {'int': 4916} |
| `systemdPssKb` | {'int': 4916} |
| `tmpfsDevShmKb` | {'int': 4916} |
| `tmpfsOtherKb` | {'int': 4916} |
| `tmpfsRunKb` | {'int': 4916} |
| `tmpfsRunUserKb` | {'int': 4916} |
| `tmpfsTailnetKb` | {'int': 4916} |
| `tmpfsTotalUsedKb` | {'int': 4916} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4916} |
| `boundedLogPssKb` | {'int': 4916} |
| `boxNodeOtherPssKb` | {'int': 4916} |
| `boxSystemPssKb` | {'int': 4916} |
| `cookiePersistPssKb` | {'int': 4916} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4916} |
| `desktopOtherPssKb` | {'int': 4916} |
| `egressTunnelPssKb` | {'int': 4916} |
| `execDaemonPrimaryPssKb` | {'int': 4916} |
| `execDaemonWindowProcesses` | {'int': 4916} |
| `execDaemonWindowPssKb` | {'int': 4916} |
| `exitWatchPssKb` | {'int': 4916} |
| `kind` | {'str': 4916} |
| `memoryTuning` | {'bool': 4916} |
| `memoryWatchPssKb` | {'int': 4916} |
| `picomPssKb` | {'int': 4916} |
| `playwrightServerPssKb` | {'int': 4916} |
| `playwrightWorkerPssKb` | {'int': 4916} |
| `sandHostPssKb` | {'int': 4916} |
| `sessionSyncPssKb` | {'int': 4916} |
| `storeFusePssKb` | {'int': 4916} |
| `supervisorPssKb` | {'int': 4916} |
| `systemdJournaldPssKb` | {'int': 4916} |
| `systemdOtherPssKb` | {'int': 4916} |
| `trustAnchorsPssKb` | {'int': 4916} |
| `uaGovernorPssKb` | {'int': 4916} |
| `unrecognizedNodeProcesses` | {'int': 4916} |
| `unrecognizedNodePssKb` | {'int': 4916} |
| `unrecognizedOtherPssKb` | {'int': 4916} |
| `webBotAuthPssKb` | {'int': 4916} |
| `websockifyPssKb` | {'int': 4916} |
| `windowRouterPssKb` | {'int': 4916} |
| `x11vncPssKb` | {'int': 4916} |
| `xfcePanelPssKb` | {'int': 4916} |
| `xfwm4PssKb` | {'int': 4916} |
| `xvfbPssKb` | {'int': 4916} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1043} |
| `kind` | {'str': 1043} |
| `source` | {'str': 1043} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4916 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
