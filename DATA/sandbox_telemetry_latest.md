# sandbox_telemetry_parse — 2027-01-01 17:19:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6497146 lines=9281
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4191 |
| `process_role_sample` | 4191 |
| `store_fuse_start` | 887 |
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
| `chromeBrowserPssKb` | {'int': 4191} |
| `chromeGpuPssKb` | {'int': 4191} |
| `chromeOtherPssKb` | {'int': 4191} |
| `chromeProcesses` | {'int': 4191} |
| `chromeProfiles` | {'int': 4191} |
| `chromeRendererMaxPssKb` | {'int': 4191} |
| `chromeRendererPssKb` | {'int': 4191} |
| `chromeRenderers` | {'int': 4191} |
| `chromeTabs` | {'int': 4191} |
| `chromeTabsProbedProfiles` | {'int': 4191} |
| `chromeUtilityPssKb` | {'int': 4191} |
| `desktopPssKb` | {'int': 4191} |
| `hostPssKb` | {'int': 4191} |
| `initMode` | {'str': 4191} |
| `kind` | {'str': 4191} |
| `memAvailableKb` | {'int': 4191} |
| `memTotalKb` | {'int': 4191} |
| `memoryTuning` | {'bool': 4191} |
| `otherPssKb` | {'int': 4191} |
| `processes` | {'int': 4191} |
| `pssFallbackProcesses` | {'int': 4191} |
| `pssShmemKb` | {'int': 4191} |
| `shmemKb` | {'int': 4191} |
| `systemdProcesses` | {'int': 4191} |
| `systemdPssKb` | {'int': 4191} |
| `tmpfsDevShmKb` | {'int': 4191} |
| `tmpfsOtherKb` | {'int': 4191} |
| `tmpfsRunKb` | {'int': 4191} |
| `tmpfsRunUserKb` | {'int': 4191} |
| `tmpfsTailnetKb` | {'int': 4191} |
| `tmpfsTotalUsedKb` | {'int': 4191} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4191} |
| `boundedLogPssKb` | {'int': 4191} |
| `boxNodeOtherPssKb` | {'int': 4191} |
| `boxSystemPssKb` | {'int': 4191} |
| `cookiePersistPssKb` | {'int': 4191} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4191} |
| `desktopOtherPssKb` | {'int': 4191} |
| `egressTunnelPssKb` | {'int': 4191} |
| `execDaemonPrimaryPssKb` | {'int': 4191} |
| `execDaemonWindowProcesses` | {'int': 4191} |
| `execDaemonWindowPssKb` | {'int': 4191} |
| `exitWatchPssKb` | {'int': 4191} |
| `kind` | {'str': 4191} |
| `memoryTuning` | {'bool': 4191} |
| `memoryWatchPssKb` | {'int': 4191} |
| `picomPssKb` | {'int': 4191} |
| `playwrightServerPssKb` | {'int': 4191} |
| `playwrightWorkerPssKb` | {'int': 4191} |
| `sandHostPssKb` | {'int': 4191} |
| `sessionSyncPssKb` | {'int': 4191} |
| `storeFusePssKb` | {'int': 4191} |
| `supervisorPssKb` | {'int': 4191} |
| `systemdJournaldPssKb` | {'int': 4191} |
| `systemdOtherPssKb` | {'int': 4191} |
| `trustAnchorsPssKb` | {'int': 4191} |
| `uaGovernorPssKb` | {'int': 4191} |
| `unrecognizedNodeProcesses` | {'int': 4191} |
| `unrecognizedNodePssKb` | {'int': 4191} |
| `unrecognizedOtherPssKb` | {'int': 4191} |
| `webBotAuthPssKb` | {'int': 4191} |
| `websockifyPssKb` | {'int': 4191} |
| `windowRouterPssKb` | {'int': 4191} |
| `x11vncPssKb` | {'int': 4191} |
| `xfcePanelPssKb` | {'int': 4191} |
| `xfwm4PssKb` | {'int': 4191} |
| `xvfbPssKb` | {'int': 4191} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 887} |
| `kind` | {'str': 887} |
| `source` | {'str': 887} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4191 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
