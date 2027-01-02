# sandbox_telemetry_parse — 2027-01-02 09:49:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7559267 lines=10800
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4876 |
| `process_role_sample` | 4876 |
| `store_fuse_start` | 1036 |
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
| `chromeBrowserPssKb` | {'int': 4876} |
| `chromeGpuPssKb` | {'int': 4876} |
| `chromeOtherPssKb` | {'int': 4876} |
| `chromeProcesses` | {'int': 4876} |
| `chromeProfiles` | {'int': 4876} |
| `chromeRendererMaxPssKb` | {'int': 4876} |
| `chromeRendererPssKb` | {'int': 4876} |
| `chromeRenderers` | {'int': 4876} |
| `chromeTabs` | {'int': 4876} |
| `chromeTabsProbedProfiles` | {'int': 4876} |
| `chromeUtilityPssKb` | {'int': 4876} |
| `desktopPssKb` | {'int': 4876} |
| `hostPssKb` | {'int': 4876} |
| `initMode` | {'str': 4876} |
| `kind` | {'str': 4876} |
| `memAvailableKb` | {'int': 4876} |
| `memTotalKb` | {'int': 4876} |
| `memoryTuning` | {'bool': 4876} |
| `otherPssKb` | {'int': 4876} |
| `processes` | {'int': 4876} |
| `pssFallbackProcesses` | {'int': 4876} |
| `pssShmemKb` | {'int': 4876} |
| `shmemKb` | {'int': 4876} |
| `systemdProcesses` | {'int': 4876} |
| `systemdPssKb` | {'int': 4876} |
| `tmpfsDevShmKb` | {'int': 4876} |
| `tmpfsOtherKb` | {'int': 4876} |
| `tmpfsRunKb` | {'int': 4876} |
| `tmpfsRunUserKb` | {'int': 4876} |
| `tmpfsTailnetKb` | {'int': 4876} |
| `tmpfsTotalUsedKb` | {'int': 4876} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4876} |
| `boundedLogPssKb` | {'int': 4876} |
| `boxNodeOtherPssKb` | {'int': 4876} |
| `boxSystemPssKb` | {'int': 4876} |
| `cookiePersistPssKb` | {'int': 4876} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4876} |
| `desktopOtherPssKb` | {'int': 4876} |
| `egressTunnelPssKb` | {'int': 4876} |
| `execDaemonPrimaryPssKb` | {'int': 4876} |
| `execDaemonWindowProcesses` | {'int': 4876} |
| `execDaemonWindowPssKb` | {'int': 4876} |
| `exitWatchPssKb` | {'int': 4876} |
| `kind` | {'str': 4876} |
| `memoryTuning` | {'bool': 4876} |
| `memoryWatchPssKb` | {'int': 4876} |
| `picomPssKb` | {'int': 4876} |
| `playwrightServerPssKb` | {'int': 4876} |
| `playwrightWorkerPssKb` | {'int': 4876} |
| `sandHostPssKb` | {'int': 4876} |
| `sessionSyncPssKb` | {'int': 4876} |
| `storeFusePssKb` | {'int': 4876} |
| `supervisorPssKb` | {'int': 4876} |
| `systemdJournaldPssKb` | {'int': 4876} |
| `systemdOtherPssKb` | {'int': 4876} |
| `trustAnchorsPssKb` | {'int': 4876} |
| `uaGovernorPssKb` | {'int': 4876} |
| `unrecognizedNodeProcesses` | {'int': 4876} |
| `unrecognizedNodePssKb` | {'int': 4876} |
| `unrecognizedOtherPssKb` | {'int': 4876} |
| `webBotAuthPssKb` | {'int': 4876} |
| `websockifyPssKb` | {'int': 4876} |
| `windowRouterPssKb` | {'int': 4876} |
| `x11vncPssKb` | {'int': 4876} |
| `xfcePanelPssKb` | {'int': 4876} |
| `xfwm4PssKb` | {'int': 4876} |
| `xvfbPssKb` | {'int': 4876} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1036} |
| `kind` | {'str': 1036} |
| `source` | {'str': 1036} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4876 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
