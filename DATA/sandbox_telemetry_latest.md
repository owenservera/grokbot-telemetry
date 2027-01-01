# sandbox_telemetry_parse — 2027-01-01 18:08:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6547060 lines=9356
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4223 |
| `process_role_sample` | 4223 |
| `store_fuse_start` | 898 |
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
| `chromeBrowserPssKb` | {'int': 4223} |
| `chromeGpuPssKb` | {'int': 4223} |
| `chromeOtherPssKb` | {'int': 4223} |
| `chromeProcesses` | {'int': 4223} |
| `chromeProfiles` | {'int': 4223} |
| `chromeRendererMaxPssKb` | {'int': 4223} |
| `chromeRendererPssKb` | {'int': 4223} |
| `chromeRenderers` | {'int': 4223} |
| `chromeTabs` | {'int': 4223} |
| `chromeTabsProbedProfiles` | {'int': 4223} |
| `chromeUtilityPssKb` | {'int': 4223} |
| `desktopPssKb` | {'int': 4223} |
| `hostPssKb` | {'int': 4223} |
| `initMode` | {'str': 4223} |
| `kind` | {'str': 4223} |
| `memAvailableKb` | {'int': 4223} |
| `memTotalKb` | {'int': 4223} |
| `memoryTuning` | {'bool': 4223} |
| `otherPssKb` | {'int': 4223} |
| `processes` | {'int': 4223} |
| `pssFallbackProcesses` | {'int': 4223} |
| `pssShmemKb` | {'int': 4223} |
| `shmemKb` | {'int': 4223} |
| `systemdProcesses` | {'int': 4223} |
| `systemdPssKb` | {'int': 4223} |
| `tmpfsDevShmKb` | {'int': 4223} |
| `tmpfsOtherKb` | {'int': 4223} |
| `tmpfsRunKb` | {'int': 4223} |
| `tmpfsRunUserKb` | {'int': 4223} |
| `tmpfsTailnetKb` | {'int': 4223} |
| `tmpfsTotalUsedKb` | {'int': 4223} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4223} |
| `boundedLogPssKb` | {'int': 4223} |
| `boxNodeOtherPssKb` | {'int': 4223} |
| `boxSystemPssKb` | {'int': 4223} |
| `cookiePersistPssKb` | {'int': 4223} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4223} |
| `desktopOtherPssKb` | {'int': 4223} |
| `egressTunnelPssKb` | {'int': 4223} |
| `execDaemonPrimaryPssKb` | {'int': 4223} |
| `execDaemonWindowProcesses` | {'int': 4223} |
| `execDaemonWindowPssKb` | {'int': 4223} |
| `exitWatchPssKb` | {'int': 4223} |
| `kind` | {'str': 4223} |
| `memoryTuning` | {'bool': 4223} |
| `memoryWatchPssKb` | {'int': 4223} |
| `picomPssKb` | {'int': 4223} |
| `playwrightServerPssKb` | {'int': 4223} |
| `playwrightWorkerPssKb` | {'int': 4223} |
| `sandHostPssKb` | {'int': 4223} |
| `sessionSyncPssKb` | {'int': 4223} |
| `storeFusePssKb` | {'int': 4223} |
| `supervisorPssKb` | {'int': 4223} |
| `systemdJournaldPssKb` | {'int': 4223} |
| `systemdOtherPssKb` | {'int': 4223} |
| `trustAnchorsPssKb` | {'int': 4223} |
| `uaGovernorPssKb` | {'int': 4223} |
| `unrecognizedNodeProcesses` | {'int': 4223} |
| `unrecognizedNodePssKb` | {'int': 4223} |
| `unrecognizedOtherPssKb` | {'int': 4223} |
| `webBotAuthPssKb` | {'int': 4223} |
| `websockifyPssKb` | {'int': 4223} |
| `windowRouterPssKb` | {'int': 4223} |
| `x11vncPssKb` | {'int': 4223} |
| `xfcePanelPssKb` | {'int': 4223} |
| `xfwm4PssKb` | {'int': 4223} |
| `xvfbPssKb` | {'int': 4223} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 898} |
| `kind` | {'str': 898} |
| `source` | {'str': 898} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4223 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
