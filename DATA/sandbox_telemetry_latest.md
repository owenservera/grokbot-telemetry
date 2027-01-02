# sandbox_telemetry_parse — 2027-01-02 08:34:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7478678 lines=10685
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4824 |
| `process_role_sample` | 4824 |
| `store_fuse_start` | 1025 |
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
| `chromeBrowserPssKb` | {'int': 4824} |
| `chromeGpuPssKb` | {'int': 4824} |
| `chromeOtherPssKb` | {'int': 4824} |
| `chromeProcesses` | {'int': 4824} |
| `chromeProfiles` | {'int': 4824} |
| `chromeRendererMaxPssKb` | {'int': 4824} |
| `chromeRendererPssKb` | {'int': 4824} |
| `chromeRenderers` | {'int': 4824} |
| `chromeTabs` | {'int': 4824} |
| `chromeTabsProbedProfiles` | {'int': 4824} |
| `chromeUtilityPssKb` | {'int': 4824} |
| `desktopPssKb` | {'int': 4824} |
| `hostPssKb` | {'int': 4824} |
| `initMode` | {'str': 4824} |
| `kind` | {'str': 4824} |
| `memAvailableKb` | {'int': 4824} |
| `memTotalKb` | {'int': 4824} |
| `memoryTuning` | {'bool': 4824} |
| `otherPssKb` | {'int': 4824} |
| `processes` | {'int': 4824} |
| `pssFallbackProcesses` | {'int': 4824} |
| `pssShmemKb` | {'int': 4824} |
| `shmemKb` | {'int': 4824} |
| `systemdProcesses` | {'int': 4824} |
| `systemdPssKb` | {'int': 4824} |
| `tmpfsDevShmKb` | {'int': 4824} |
| `tmpfsOtherKb` | {'int': 4824} |
| `tmpfsRunKb` | {'int': 4824} |
| `tmpfsRunUserKb` | {'int': 4824} |
| `tmpfsTailnetKb` | {'int': 4824} |
| `tmpfsTotalUsedKb` | {'int': 4824} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4824} |
| `boundedLogPssKb` | {'int': 4824} |
| `boxNodeOtherPssKb` | {'int': 4824} |
| `boxSystemPssKb` | {'int': 4824} |
| `cookiePersistPssKb` | {'int': 4824} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4824} |
| `desktopOtherPssKb` | {'int': 4824} |
| `egressTunnelPssKb` | {'int': 4824} |
| `execDaemonPrimaryPssKb` | {'int': 4824} |
| `execDaemonWindowProcesses` | {'int': 4824} |
| `execDaemonWindowPssKb` | {'int': 4824} |
| `exitWatchPssKb` | {'int': 4824} |
| `kind` | {'str': 4824} |
| `memoryTuning` | {'bool': 4824} |
| `memoryWatchPssKb` | {'int': 4824} |
| `picomPssKb` | {'int': 4824} |
| `playwrightServerPssKb` | {'int': 4824} |
| `playwrightWorkerPssKb` | {'int': 4824} |
| `sandHostPssKb` | {'int': 4824} |
| `sessionSyncPssKb` | {'int': 4824} |
| `storeFusePssKb` | {'int': 4824} |
| `supervisorPssKb` | {'int': 4824} |
| `systemdJournaldPssKb` | {'int': 4824} |
| `systemdOtherPssKb` | {'int': 4824} |
| `trustAnchorsPssKb` | {'int': 4824} |
| `uaGovernorPssKb` | {'int': 4824} |
| `unrecognizedNodeProcesses` | {'int': 4824} |
| `unrecognizedNodePssKb` | {'int': 4824} |
| `unrecognizedOtherPssKb` | {'int': 4824} |
| `webBotAuthPssKb` | {'int': 4824} |
| `websockifyPssKb` | {'int': 4824} |
| `windowRouterPssKb` | {'int': 4824} |
| `x11vncPssKb` | {'int': 4824} |
| `xfcePanelPssKb` | {'int': 4824} |
| `xfwm4PssKb` | {'int': 4824} |
| `xvfbPssKb` | {'int': 4824} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1025} |
| `kind` | {'str': 1025} |
| `source` | {'str': 1025} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4824 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
