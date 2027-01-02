# sandbox_telemetry_parse — 2027-01-02 05:15:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7261545 lines=10374
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4684 |
| `process_role_sample` | 4684 |
| `store_fuse_start` | 994 |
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
| `chromeBrowserPssKb` | {'int': 4684} |
| `chromeGpuPssKb` | {'int': 4684} |
| `chromeOtherPssKb` | {'int': 4684} |
| `chromeProcesses` | {'int': 4684} |
| `chromeProfiles` | {'int': 4684} |
| `chromeRendererMaxPssKb` | {'int': 4684} |
| `chromeRendererPssKb` | {'int': 4684} |
| `chromeRenderers` | {'int': 4684} |
| `chromeTabs` | {'int': 4684} |
| `chromeTabsProbedProfiles` | {'int': 4684} |
| `chromeUtilityPssKb` | {'int': 4684} |
| `desktopPssKb` | {'int': 4684} |
| `hostPssKb` | {'int': 4684} |
| `initMode` | {'str': 4684} |
| `kind` | {'str': 4684} |
| `memAvailableKb` | {'int': 4684} |
| `memTotalKb` | {'int': 4684} |
| `memoryTuning` | {'bool': 4684} |
| `otherPssKb` | {'int': 4684} |
| `processes` | {'int': 4684} |
| `pssFallbackProcesses` | {'int': 4684} |
| `pssShmemKb` | {'int': 4684} |
| `shmemKb` | {'int': 4684} |
| `systemdProcesses` | {'int': 4684} |
| `systemdPssKb` | {'int': 4684} |
| `tmpfsDevShmKb` | {'int': 4684} |
| `tmpfsOtherKb` | {'int': 4684} |
| `tmpfsRunKb` | {'int': 4684} |
| `tmpfsRunUserKb` | {'int': 4684} |
| `tmpfsTailnetKb` | {'int': 4684} |
| `tmpfsTotalUsedKb` | {'int': 4684} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4684} |
| `boundedLogPssKb` | {'int': 4684} |
| `boxNodeOtherPssKb` | {'int': 4684} |
| `boxSystemPssKb` | {'int': 4684} |
| `cookiePersistPssKb` | {'int': 4684} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4684} |
| `desktopOtherPssKb` | {'int': 4684} |
| `egressTunnelPssKb` | {'int': 4684} |
| `execDaemonPrimaryPssKb` | {'int': 4684} |
| `execDaemonWindowProcesses` | {'int': 4684} |
| `execDaemonWindowPssKb` | {'int': 4684} |
| `exitWatchPssKb` | {'int': 4684} |
| `kind` | {'str': 4684} |
| `memoryTuning` | {'bool': 4684} |
| `memoryWatchPssKb` | {'int': 4684} |
| `picomPssKb` | {'int': 4684} |
| `playwrightServerPssKb` | {'int': 4684} |
| `playwrightWorkerPssKb` | {'int': 4684} |
| `sandHostPssKb` | {'int': 4684} |
| `sessionSyncPssKb` | {'int': 4684} |
| `storeFusePssKb` | {'int': 4684} |
| `supervisorPssKb` | {'int': 4684} |
| `systemdJournaldPssKb` | {'int': 4684} |
| `systemdOtherPssKb` | {'int': 4684} |
| `trustAnchorsPssKb` | {'int': 4684} |
| `uaGovernorPssKb` | {'int': 4684} |
| `unrecognizedNodeProcesses` | {'int': 4684} |
| `unrecognizedNodePssKb` | {'int': 4684} |
| `unrecognizedOtherPssKb` | {'int': 4684} |
| `webBotAuthPssKb` | {'int': 4684} |
| `websockifyPssKb` | {'int': 4684} |
| `windowRouterPssKb` | {'int': 4684} |
| `x11vncPssKb` | {'int': 4684} |
| `xfcePanelPssKb` | {'int': 4684} |
| `xfwm4PssKb` | {'int': 4684} |
| `xvfbPssKb` | {'int': 4684} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 994} |
| `kind` | {'str': 994} |
| `source` | {'str': 994} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4684 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
