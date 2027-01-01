# sandbox_telemetry_parse — 2027-01-01 17:10:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6487796 lines=9267
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4185 |
| `process_role_sample` | 4185 |
| `store_fuse_start` | 885 |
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
| `chromeBrowserPssKb` | {'int': 4185} |
| `chromeGpuPssKb` | {'int': 4185} |
| `chromeOtherPssKb` | {'int': 4185} |
| `chromeProcesses` | {'int': 4185} |
| `chromeProfiles` | {'int': 4185} |
| `chromeRendererMaxPssKb` | {'int': 4185} |
| `chromeRendererPssKb` | {'int': 4185} |
| `chromeRenderers` | {'int': 4185} |
| `chromeTabs` | {'int': 4185} |
| `chromeTabsProbedProfiles` | {'int': 4185} |
| `chromeUtilityPssKb` | {'int': 4185} |
| `desktopPssKb` | {'int': 4185} |
| `hostPssKb` | {'int': 4185} |
| `initMode` | {'str': 4185} |
| `kind` | {'str': 4185} |
| `memAvailableKb` | {'int': 4185} |
| `memTotalKb` | {'int': 4185} |
| `memoryTuning` | {'bool': 4185} |
| `otherPssKb` | {'int': 4185} |
| `processes` | {'int': 4185} |
| `pssFallbackProcesses` | {'int': 4185} |
| `pssShmemKb` | {'int': 4185} |
| `shmemKb` | {'int': 4185} |
| `systemdProcesses` | {'int': 4185} |
| `systemdPssKb` | {'int': 4185} |
| `tmpfsDevShmKb` | {'int': 4185} |
| `tmpfsOtherKb` | {'int': 4185} |
| `tmpfsRunKb` | {'int': 4185} |
| `tmpfsRunUserKb` | {'int': 4185} |
| `tmpfsTailnetKb` | {'int': 4185} |
| `tmpfsTotalUsedKb` | {'int': 4185} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4185} |
| `boundedLogPssKb` | {'int': 4185} |
| `boxNodeOtherPssKb` | {'int': 4185} |
| `boxSystemPssKb` | {'int': 4185} |
| `cookiePersistPssKb` | {'int': 4185} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4185} |
| `desktopOtherPssKb` | {'int': 4185} |
| `egressTunnelPssKb` | {'int': 4185} |
| `execDaemonPrimaryPssKb` | {'int': 4185} |
| `execDaemonWindowProcesses` | {'int': 4185} |
| `execDaemonWindowPssKb` | {'int': 4185} |
| `exitWatchPssKb` | {'int': 4185} |
| `kind` | {'str': 4185} |
| `memoryTuning` | {'bool': 4185} |
| `memoryWatchPssKb` | {'int': 4185} |
| `picomPssKb` | {'int': 4185} |
| `playwrightServerPssKb` | {'int': 4185} |
| `playwrightWorkerPssKb` | {'int': 4185} |
| `sandHostPssKb` | {'int': 4185} |
| `sessionSyncPssKb` | {'int': 4185} |
| `storeFusePssKb` | {'int': 4185} |
| `supervisorPssKb` | {'int': 4185} |
| `systemdJournaldPssKb` | {'int': 4185} |
| `systemdOtherPssKb` | {'int': 4185} |
| `trustAnchorsPssKb` | {'int': 4185} |
| `uaGovernorPssKb` | {'int': 4185} |
| `unrecognizedNodeProcesses` | {'int': 4185} |
| `unrecognizedNodePssKb` | {'int': 4185} |
| `unrecognizedOtherPssKb` | {'int': 4185} |
| `webBotAuthPssKb` | {'int': 4185} |
| `websockifyPssKb` | {'int': 4185} |
| `windowRouterPssKb` | {'int': 4185} |
| `x11vncPssKb` | {'int': 4185} |
| `xfcePanelPssKb` | {'int': 4185} |
| `xfwm4PssKb` | {'int': 4185} |
| `xvfbPssKb` | {'int': 4185} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 885} |
| `kind` | {'str': 885} |
| `source` | {'str': 885} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4185 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
