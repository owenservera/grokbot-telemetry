# sandbox_telemetry_parse — 2027-01-01 08:20:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5921721 lines=8455
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3820 |
| `process_role_sample` | 3820 |
| `store_fuse_start` | 803 |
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
| `chromeBrowserPssKb` | {'int': 3820} |
| `chromeGpuPssKb` | {'int': 3820} |
| `chromeOtherPssKb` | {'int': 3820} |
| `chromeProcesses` | {'int': 3820} |
| `chromeProfiles` | {'int': 3820} |
| `chromeRendererMaxPssKb` | {'int': 3820} |
| `chromeRendererPssKb` | {'int': 3820} |
| `chromeRenderers` | {'int': 3820} |
| `chromeTabs` | {'int': 3820} |
| `chromeTabsProbedProfiles` | {'int': 3820} |
| `chromeUtilityPssKb` | {'int': 3820} |
| `desktopPssKb` | {'int': 3820} |
| `hostPssKb` | {'int': 3820} |
| `initMode` | {'str': 3820} |
| `kind` | {'str': 3820} |
| `memAvailableKb` | {'int': 3820} |
| `memTotalKb` | {'int': 3820} |
| `memoryTuning` | {'bool': 3820} |
| `otherPssKb` | {'int': 3820} |
| `processes` | {'int': 3820} |
| `pssFallbackProcesses` | {'int': 3820} |
| `pssShmemKb` | {'int': 3820} |
| `shmemKb` | {'int': 3820} |
| `systemdProcesses` | {'int': 3820} |
| `systemdPssKb` | {'int': 3820} |
| `tmpfsDevShmKb` | {'int': 3820} |
| `tmpfsOtherKb` | {'int': 3820} |
| `tmpfsRunKb` | {'int': 3820} |
| `tmpfsRunUserKb` | {'int': 3820} |
| `tmpfsTailnetKb` | {'int': 3820} |
| `tmpfsTotalUsedKb` | {'int': 3820} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3820} |
| `boundedLogPssKb` | {'int': 3820} |
| `boxNodeOtherPssKb` | {'int': 3820} |
| `boxSystemPssKb` | {'int': 3820} |
| `cookiePersistPssKb` | {'int': 3820} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3820} |
| `desktopOtherPssKb` | {'int': 3820} |
| `egressTunnelPssKb` | {'int': 3820} |
| `execDaemonPrimaryPssKb` | {'int': 3820} |
| `execDaemonWindowProcesses` | {'int': 3820} |
| `execDaemonWindowPssKb` | {'int': 3820} |
| `exitWatchPssKb` | {'int': 3820} |
| `kind` | {'str': 3820} |
| `memoryTuning` | {'bool': 3820} |
| `memoryWatchPssKb` | {'int': 3820} |
| `picomPssKb` | {'int': 3820} |
| `playwrightServerPssKb` | {'int': 3820} |
| `playwrightWorkerPssKb` | {'int': 3820} |
| `sandHostPssKb` | {'int': 3820} |
| `sessionSyncPssKb` | {'int': 3820} |
| `storeFusePssKb` | {'int': 3820} |
| `supervisorPssKb` | {'int': 3820} |
| `systemdJournaldPssKb` | {'int': 3820} |
| `systemdOtherPssKb` | {'int': 3820} |
| `trustAnchorsPssKb` | {'int': 3820} |
| `uaGovernorPssKb` | {'int': 3820} |
| `unrecognizedNodeProcesses` | {'int': 3820} |
| `unrecognizedNodePssKb` | {'int': 3820} |
| `unrecognizedOtherPssKb` | {'int': 3820} |
| `webBotAuthPssKb` | {'int': 3820} |
| `websockifyPssKb` | {'int': 3820} |
| `windowRouterPssKb` | {'int': 3820} |
| `x11vncPssKb` | {'int': 3820} |
| `xfcePanelPssKb` | {'int': 3820} |
| `xfwm4PssKb` | {'int': 3820} |
| `xvfbPssKb` | {'int': 3820} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 803} |
| `kind` | {'str': 803} |
| `source` | {'str': 803} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3820 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
