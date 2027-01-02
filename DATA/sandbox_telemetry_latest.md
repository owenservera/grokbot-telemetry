# sandbox_telemetry_parse — 2027-01-02 03:52:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7170080 lines=10244
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4625 |
| `process_role_sample` | 4625 |
| `store_fuse_start` | 982 |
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
| `chromeBrowserPssKb` | {'int': 4625} |
| `chromeGpuPssKb` | {'int': 4625} |
| `chromeOtherPssKb` | {'int': 4625} |
| `chromeProcesses` | {'int': 4625} |
| `chromeProfiles` | {'int': 4625} |
| `chromeRendererMaxPssKb` | {'int': 4625} |
| `chromeRendererPssKb` | {'int': 4625} |
| `chromeRenderers` | {'int': 4625} |
| `chromeTabs` | {'int': 4625} |
| `chromeTabsProbedProfiles` | {'int': 4625} |
| `chromeUtilityPssKb` | {'int': 4625} |
| `desktopPssKb` | {'int': 4625} |
| `hostPssKb` | {'int': 4625} |
| `initMode` | {'str': 4625} |
| `kind` | {'str': 4625} |
| `memAvailableKb` | {'int': 4625} |
| `memTotalKb` | {'int': 4625} |
| `memoryTuning` | {'bool': 4625} |
| `otherPssKb` | {'int': 4625} |
| `processes` | {'int': 4625} |
| `pssFallbackProcesses` | {'int': 4625} |
| `pssShmemKb` | {'int': 4625} |
| `shmemKb` | {'int': 4625} |
| `systemdProcesses` | {'int': 4625} |
| `systemdPssKb` | {'int': 4625} |
| `tmpfsDevShmKb` | {'int': 4625} |
| `tmpfsOtherKb` | {'int': 4625} |
| `tmpfsRunKb` | {'int': 4625} |
| `tmpfsRunUserKb` | {'int': 4625} |
| `tmpfsTailnetKb` | {'int': 4625} |
| `tmpfsTotalUsedKb` | {'int': 4625} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4625} |
| `boundedLogPssKb` | {'int': 4625} |
| `boxNodeOtherPssKb` | {'int': 4625} |
| `boxSystemPssKb` | {'int': 4625} |
| `cookiePersistPssKb` | {'int': 4625} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4625} |
| `desktopOtherPssKb` | {'int': 4625} |
| `egressTunnelPssKb` | {'int': 4625} |
| `execDaemonPrimaryPssKb` | {'int': 4625} |
| `execDaemonWindowProcesses` | {'int': 4625} |
| `execDaemonWindowPssKb` | {'int': 4625} |
| `exitWatchPssKb` | {'int': 4625} |
| `kind` | {'str': 4625} |
| `memoryTuning` | {'bool': 4625} |
| `memoryWatchPssKb` | {'int': 4625} |
| `picomPssKb` | {'int': 4625} |
| `playwrightServerPssKb` | {'int': 4625} |
| `playwrightWorkerPssKb` | {'int': 4625} |
| `sandHostPssKb` | {'int': 4625} |
| `sessionSyncPssKb` | {'int': 4625} |
| `storeFusePssKb` | {'int': 4625} |
| `supervisorPssKb` | {'int': 4625} |
| `systemdJournaldPssKb` | {'int': 4625} |
| `systemdOtherPssKb` | {'int': 4625} |
| `trustAnchorsPssKb` | {'int': 4625} |
| `uaGovernorPssKb` | {'int': 4625} |
| `unrecognizedNodeProcesses` | {'int': 4625} |
| `unrecognizedNodePssKb` | {'int': 4625} |
| `unrecognizedOtherPssKb` | {'int': 4625} |
| `webBotAuthPssKb` | {'int': 4625} |
| `websockifyPssKb` | {'int': 4625} |
| `windowRouterPssKb` | {'int': 4625} |
| `x11vncPssKb` | {'int': 4625} |
| `xfcePanelPssKb` | {'int': 4625} |
| `xfwm4PssKb` | {'int': 4625} |
| `xvfbPssKb` | {'int': 4625} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 982} |
| `kind` | {'str': 982} |
| `source` | {'str': 982} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4625 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
