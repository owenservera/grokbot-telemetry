# sandbox_telemetry_parse — 2027-01-01 06:59:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5831867 lines=8328
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3762 |
| `process_role_sample` | 3762 |
| `store_fuse_start` | 792 |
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
| `chromeBrowserPssKb` | {'int': 3762} |
| `chromeGpuPssKb` | {'int': 3762} |
| `chromeOtherPssKb` | {'int': 3762} |
| `chromeProcesses` | {'int': 3762} |
| `chromeProfiles` | {'int': 3762} |
| `chromeRendererMaxPssKb` | {'int': 3762} |
| `chromeRendererPssKb` | {'int': 3762} |
| `chromeRenderers` | {'int': 3762} |
| `chromeTabs` | {'int': 3762} |
| `chromeTabsProbedProfiles` | {'int': 3762} |
| `chromeUtilityPssKb` | {'int': 3762} |
| `desktopPssKb` | {'int': 3762} |
| `hostPssKb` | {'int': 3762} |
| `initMode` | {'str': 3762} |
| `kind` | {'str': 3762} |
| `memAvailableKb` | {'int': 3762} |
| `memTotalKb` | {'int': 3762} |
| `memoryTuning` | {'bool': 3762} |
| `otherPssKb` | {'int': 3762} |
| `processes` | {'int': 3762} |
| `pssFallbackProcesses` | {'int': 3762} |
| `pssShmemKb` | {'int': 3762} |
| `shmemKb` | {'int': 3762} |
| `systemdProcesses` | {'int': 3762} |
| `systemdPssKb` | {'int': 3762} |
| `tmpfsDevShmKb` | {'int': 3762} |
| `tmpfsOtherKb` | {'int': 3762} |
| `tmpfsRunKb` | {'int': 3762} |
| `tmpfsRunUserKb` | {'int': 3762} |
| `tmpfsTailnetKb` | {'int': 3762} |
| `tmpfsTotalUsedKb` | {'int': 3762} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3762} |
| `boundedLogPssKb` | {'int': 3762} |
| `boxNodeOtherPssKb` | {'int': 3762} |
| `boxSystemPssKb` | {'int': 3762} |
| `cookiePersistPssKb` | {'int': 3762} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3762} |
| `desktopOtherPssKb` | {'int': 3762} |
| `egressTunnelPssKb` | {'int': 3762} |
| `execDaemonPrimaryPssKb` | {'int': 3762} |
| `execDaemonWindowProcesses` | {'int': 3762} |
| `execDaemonWindowPssKb` | {'int': 3762} |
| `exitWatchPssKb` | {'int': 3762} |
| `kind` | {'str': 3762} |
| `memoryTuning` | {'bool': 3762} |
| `memoryWatchPssKb` | {'int': 3762} |
| `picomPssKb` | {'int': 3762} |
| `playwrightServerPssKb` | {'int': 3762} |
| `playwrightWorkerPssKb` | {'int': 3762} |
| `sandHostPssKb` | {'int': 3762} |
| `sessionSyncPssKb` | {'int': 3762} |
| `storeFusePssKb` | {'int': 3762} |
| `supervisorPssKb` | {'int': 3762} |
| `systemdJournaldPssKb` | {'int': 3762} |
| `systemdOtherPssKb` | {'int': 3762} |
| `trustAnchorsPssKb` | {'int': 3762} |
| `uaGovernorPssKb` | {'int': 3762} |
| `unrecognizedNodeProcesses` | {'int': 3762} |
| `unrecognizedNodePssKb` | {'int': 3762} |
| `unrecognizedOtherPssKb` | {'int': 3762} |
| `webBotAuthPssKb` | {'int': 3762} |
| `websockifyPssKb` | {'int': 3762} |
| `windowRouterPssKb` | {'int': 3762} |
| `x11vncPssKb` | {'int': 3762} |
| `xfcePanelPssKb` | {'int': 3762} |
| `xfwm4PssKb` | {'int': 3762} |
| `xvfbPssKb` | {'int': 3762} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 792} |
| `kind` | {'str': 792} |
| `source` | {'str': 792} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3762 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
