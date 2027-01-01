# sandbox_telemetry_parse — 2027-01-01 01:10:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5454505 lines=7781
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3519 |
| `process_role_sample` | 3519 |
| `store_fuse_start` | 731 |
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
| `chromeBrowserPssKb` | {'int': 3519} |
| `chromeGpuPssKb` | {'int': 3519} |
| `chromeOtherPssKb` | {'int': 3519} |
| `chromeProcesses` | {'int': 3519} |
| `chromeProfiles` | {'int': 3519} |
| `chromeRendererMaxPssKb` | {'int': 3519} |
| `chromeRendererPssKb` | {'int': 3519} |
| `chromeRenderers` | {'int': 3519} |
| `chromeTabs` | {'int': 3519} |
| `chromeTabsProbedProfiles` | {'int': 3519} |
| `chromeUtilityPssKb` | {'int': 3519} |
| `desktopPssKb` | {'int': 3519} |
| `hostPssKb` | {'int': 3519} |
| `initMode` | {'str': 3519} |
| `kind` | {'str': 3519} |
| `memAvailableKb` | {'int': 3519} |
| `memTotalKb` | {'int': 3519} |
| `memoryTuning` | {'bool': 3519} |
| `otherPssKb` | {'int': 3519} |
| `processes` | {'int': 3519} |
| `pssFallbackProcesses` | {'int': 3519} |
| `pssShmemKb` | {'int': 3519} |
| `shmemKb` | {'int': 3519} |
| `systemdProcesses` | {'int': 3519} |
| `systemdPssKb` | {'int': 3519} |
| `tmpfsDevShmKb` | {'int': 3519} |
| `tmpfsOtherKb` | {'int': 3519} |
| `tmpfsRunKb` | {'int': 3519} |
| `tmpfsRunUserKb` | {'int': 3519} |
| `tmpfsTailnetKb` | {'int': 3519} |
| `tmpfsTotalUsedKb` | {'int': 3519} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3519} |
| `boundedLogPssKb` | {'int': 3519} |
| `boxNodeOtherPssKb` | {'int': 3519} |
| `boxSystemPssKb` | {'int': 3519} |
| `cookiePersistPssKb` | {'int': 3519} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3519} |
| `desktopOtherPssKb` | {'int': 3519} |
| `egressTunnelPssKb` | {'int': 3519} |
| `execDaemonPrimaryPssKb` | {'int': 3519} |
| `execDaemonWindowProcesses` | {'int': 3519} |
| `execDaemonWindowPssKb` | {'int': 3519} |
| `exitWatchPssKb` | {'int': 3519} |
| `kind` | {'str': 3519} |
| `memoryTuning` | {'bool': 3519} |
| `memoryWatchPssKb` | {'int': 3519} |
| `picomPssKb` | {'int': 3519} |
| `playwrightServerPssKb` | {'int': 3519} |
| `playwrightWorkerPssKb` | {'int': 3519} |
| `sandHostPssKb` | {'int': 3519} |
| `sessionSyncPssKb` | {'int': 3519} |
| `storeFusePssKb` | {'int': 3519} |
| `supervisorPssKb` | {'int': 3519} |
| `systemdJournaldPssKb` | {'int': 3519} |
| `systemdOtherPssKb` | {'int': 3519} |
| `trustAnchorsPssKb` | {'int': 3519} |
| `uaGovernorPssKb` | {'int': 3519} |
| `unrecognizedNodeProcesses` | {'int': 3519} |
| `unrecognizedNodePssKb` | {'int': 3519} |
| `unrecognizedOtherPssKb` | {'int': 3519} |
| `webBotAuthPssKb` | {'int': 3519} |
| `websockifyPssKb` | {'int': 3519} |
| `windowRouterPssKb` | {'int': 3519} |
| `x11vncPssKb` | {'int': 3519} |
| `xfcePanelPssKb` | {'int': 3519} |
| `xfwm4PssKb` | {'int': 3519} |
| `xvfbPssKb` | {'int': 3519} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 731} |
| `kind` | {'str': 731} |
| `source` | {'str': 731} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3519 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
