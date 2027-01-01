# sandbox_telemetry_parse — 2027-01-01 10:23:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6050588 lines=8642
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3903 |
| `process_role_sample` | 3903 |
| `store_fuse_start` | 824 |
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
| `chromeBrowserPssKb` | {'int': 3903} |
| `chromeGpuPssKb` | {'int': 3903} |
| `chromeOtherPssKb` | {'int': 3903} |
| `chromeProcesses` | {'int': 3903} |
| `chromeProfiles` | {'int': 3903} |
| `chromeRendererMaxPssKb` | {'int': 3903} |
| `chromeRendererPssKb` | {'int': 3903} |
| `chromeRenderers` | {'int': 3903} |
| `chromeTabs` | {'int': 3903} |
| `chromeTabsProbedProfiles` | {'int': 3903} |
| `chromeUtilityPssKb` | {'int': 3903} |
| `desktopPssKb` | {'int': 3903} |
| `hostPssKb` | {'int': 3903} |
| `initMode` | {'str': 3903} |
| `kind` | {'str': 3903} |
| `memAvailableKb` | {'int': 3903} |
| `memTotalKb` | {'int': 3903} |
| `memoryTuning` | {'bool': 3903} |
| `otherPssKb` | {'int': 3903} |
| `processes` | {'int': 3903} |
| `pssFallbackProcesses` | {'int': 3903} |
| `pssShmemKb` | {'int': 3903} |
| `shmemKb` | {'int': 3903} |
| `systemdProcesses` | {'int': 3903} |
| `systemdPssKb` | {'int': 3903} |
| `tmpfsDevShmKb` | {'int': 3903} |
| `tmpfsOtherKb` | {'int': 3903} |
| `tmpfsRunKb` | {'int': 3903} |
| `tmpfsRunUserKb` | {'int': 3903} |
| `tmpfsTailnetKb` | {'int': 3903} |
| `tmpfsTotalUsedKb` | {'int': 3903} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3903} |
| `boundedLogPssKb` | {'int': 3903} |
| `boxNodeOtherPssKb` | {'int': 3903} |
| `boxSystemPssKb` | {'int': 3903} |
| `cookiePersistPssKb` | {'int': 3903} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3903} |
| `desktopOtherPssKb` | {'int': 3903} |
| `egressTunnelPssKb` | {'int': 3903} |
| `execDaemonPrimaryPssKb` | {'int': 3903} |
| `execDaemonWindowProcesses` | {'int': 3903} |
| `execDaemonWindowPssKb` | {'int': 3903} |
| `exitWatchPssKb` | {'int': 3903} |
| `kind` | {'str': 3903} |
| `memoryTuning` | {'bool': 3903} |
| `memoryWatchPssKb` | {'int': 3903} |
| `picomPssKb` | {'int': 3903} |
| `playwrightServerPssKb` | {'int': 3903} |
| `playwrightWorkerPssKb` | {'int': 3903} |
| `sandHostPssKb` | {'int': 3903} |
| `sessionSyncPssKb` | {'int': 3903} |
| `storeFusePssKb` | {'int': 3903} |
| `supervisorPssKb` | {'int': 3903} |
| `systemdJournaldPssKb` | {'int': 3903} |
| `systemdOtherPssKb` | {'int': 3903} |
| `trustAnchorsPssKb` | {'int': 3903} |
| `uaGovernorPssKb` | {'int': 3903} |
| `unrecognizedNodeProcesses` | {'int': 3903} |
| `unrecognizedNodePssKb` | {'int': 3903} |
| `unrecognizedOtherPssKb` | {'int': 3903} |
| `webBotAuthPssKb` | {'int': 3903} |
| `websockifyPssKb` | {'int': 3903} |
| `windowRouterPssKb` | {'int': 3903} |
| `x11vncPssKb` | {'int': 3903} |
| `xfcePanelPssKb` | {'int': 3903} |
| `xfwm4PssKb` | {'int': 3903} |
| `xvfbPssKb` | {'int': 3903} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 824} |
| `kind` | {'str': 824} |
| `source` | {'str': 824} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3903 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
