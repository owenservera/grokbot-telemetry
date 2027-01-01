# sandbox_telemetry_parse — 2027-01-01 17:44:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6525146 lines=9322
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4209 |
| `process_role_sample` | 4209 |
| `store_fuse_start` | 892 |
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
| `chromeBrowserPssKb` | {'int': 4209} |
| `chromeGpuPssKb` | {'int': 4209} |
| `chromeOtherPssKb` | {'int': 4209} |
| `chromeProcesses` | {'int': 4209} |
| `chromeProfiles` | {'int': 4209} |
| `chromeRendererMaxPssKb` | {'int': 4209} |
| `chromeRendererPssKb` | {'int': 4209} |
| `chromeRenderers` | {'int': 4209} |
| `chromeTabs` | {'int': 4209} |
| `chromeTabsProbedProfiles` | {'int': 4209} |
| `chromeUtilityPssKb` | {'int': 4209} |
| `desktopPssKb` | {'int': 4209} |
| `hostPssKb` | {'int': 4209} |
| `initMode` | {'str': 4209} |
| `kind` | {'str': 4209} |
| `memAvailableKb` | {'int': 4209} |
| `memTotalKb` | {'int': 4209} |
| `memoryTuning` | {'bool': 4209} |
| `otherPssKb` | {'int': 4209} |
| `processes` | {'int': 4209} |
| `pssFallbackProcesses` | {'int': 4209} |
| `pssShmemKb` | {'int': 4209} |
| `shmemKb` | {'int': 4209} |
| `systemdProcesses` | {'int': 4209} |
| `systemdPssKb` | {'int': 4209} |
| `tmpfsDevShmKb` | {'int': 4209} |
| `tmpfsOtherKb` | {'int': 4209} |
| `tmpfsRunKb` | {'int': 4209} |
| `tmpfsRunUserKb` | {'int': 4209} |
| `tmpfsTailnetKb` | {'int': 4209} |
| `tmpfsTotalUsedKb` | {'int': 4209} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4209} |
| `boundedLogPssKb` | {'int': 4209} |
| `boxNodeOtherPssKb` | {'int': 4209} |
| `boxSystemPssKb` | {'int': 4209} |
| `cookiePersistPssKb` | {'int': 4209} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4209} |
| `desktopOtherPssKb` | {'int': 4209} |
| `egressTunnelPssKb` | {'int': 4209} |
| `execDaemonPrimaryPssKb` | {'int': 4209} |
| `execDaemonWindowProcesses` | {'int': 4209} |
| `execDaemonWindowPssKb` | {'int': 4209} |
| `exitWatchPssKb` | {'int': 4209} |
| `kind` | {'str': 4209} |
| `memoryTuning` | {'bool': 4209} |
| `memoryWatchPssKb` | {'int': 4209} |
| `picomPssKb` | {'int': 4209} |
| `playwrightServerPssKb` | {'int': 4209} |
| `playwrightWorkerPssKb` | {'int': 4209} |
| `sandHostPssKb` | {'int': 4209} |
| `sessionSyncPssKb` | {'int': 4209} |
| `storeFusePssKb` | {'int': 4209} |
| `supervisorPssKb` | {'int': 4209} |
| `systemdJournaldPssKb` | {'int': 4209} |
| `systemdOtherPssKb` | {'int': 4209} |
| `trustAnchorsPssKb` | {'int': 4209} |
| `uaGovernorPssKb` | {'int': 4209} |
| `unrecognizedNodeProcesses` | {'int': 4209} |
| `unrecognizedNodePssKb` | {'int': 4209} |
| `unrecognizedOtherPssKb` | {'int': 4209} |
| `webBotAuthPssKb` | {'int': 4209} |
| `websockifyPssKb` | {'int': 4209} |
| `windowRouterPssKb` | {'int': 4209} |
| `x11vncPssKb` | {'int': 4209} |
| `xfcePanelPssKb` | {'int': 4209} |
| `xfwm4PssKb` | {'int': 4209} |
| `xvfbPssKb` | {'int': 4209} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 892} |
| `kind` | {'str': 892} |
| `source` | {'str': 892} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4209 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
