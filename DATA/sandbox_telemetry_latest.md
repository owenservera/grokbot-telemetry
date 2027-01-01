# sandbox_telemetry_parse — 2027-01-01 01:14:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5457648 lines=7786
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3521 |
| `process_role_sample` | 3521 |
| `store_fuse_start` | 732 |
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
| `chromeBrowserPssKb` | {'int': 3521} |
| `chromeGpuPssKb` | {'int': 3521} |
| `chromeOtherPssKb` | {'int': 3521} |
| `chromeProcesses` | {'int': 3521} |
| `chromeProfiles` | {'int': 3521} |
| `chromeRendererMaxPssKb` | {'int': 3521} |
| `chromeRendererPssKb` | {'int': 3521} |
| `chromeRenderers` | {'int': 3521} |
| `chromeTabs` | {'int': 3521} |
| `chromeTabsProbedProfiles` | {'int': 3521} |
| `chromeUtilityPssKb` | {'int': 3521} |
| `desktopPssKb` | {'int': 3521} |
| `hostPssKb` | {'int': 3521} |
| `initMode` | {'str': 3521} |
| `kind` | {'str': 3521} |
| `memAvailableKb` | {'int': 3521} |
| `memTotalKb` | {'int': 3521} |
| `memoryTuning` | {'bool': 3521} |
| `otherPssKb` | {'int': 3521} |
| `processes` | {'int': 3521} |
| `pssFallbackProcesses` | {'int': 3521} |
| `pssShmemKb` | {'int': 3521} |
| `shmemKb` | {'int': 3521} |
| `systemdProcesses` | {'int': 3521} |
| `systemdPssKb` | {'int': 3521} |
| `tmpfsDevShmKb` | {'int': 3521} |
| `tmpfsOtherKb` | {'int': 3521} |
| `tmpfsRunKb` | {'int': 3521} |
| `tmpfsRunUserKb` | {'int': 3521} |
| `tmpfsTailnetKb` | {'int': 3521} |
| `tmpfsTotalUsedKb` | {'int': 3521} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3521} |
| `boundedLogPssKb` | {'int': 3521} |
| `boxNodeOtherPssKb` | {'int': 3521} |
| `boxSystemPssKb` | {'int': 3521} |
| `cookiePersistPssKb` | {'int': 3521} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3521} |
| `desktopOtherPssKb` | {'int': 3521} |
| `egressTunnelPssKb` | {'int': 3521} |
| `execDaemonPrimaryPssKb` | {'int': 3521} |
| `execDaemonWindowProcesses` | {'int': 3521} |
| `execDaemonWindowPssKb` | {'int': 3521} |
| `exitWatchPssKb` | {'int': 3521} |
| `kind` | {'str': 3521} |
| `memoryTuning` | {'bool': 3521} |
| `memoryWatchPssKb` | {'int': 3521} |
| `picomPssKb` | {'int': 3521} |
| `playwrightServerPssKb` | {'int': 3521} |
| `playwrightWorkerPssKb` | {'int': 3521} |
| `sandHostPssKb` | {'int': 3521} |
| `sessionSyncPssKb` | {'int': 3521} |
| `storeFusePssKb` | {'int': 3521} |
| `supervisorPssKb` | {'int': 3521} |
| `systemdJournaldPssKb` | {'int': 3521} |
| `systemdOtherPssKb` | {'int': 3521} |
| `trustAnchorsPssKb` | {'int': 3521} |
| `uaGovernorPssKb` | {'int': 3521} |
| `unrecognizedNodeProcesses` | {'int': 3521} |
| `unrecognizedNodePssKb` | {'int': 3521} |
| `unrecognizedOtherPssKb` | {'int': 3521} |
| `webBotAuthPssKb` | {'int': 3521} |
| `websockifyPssKb` | {'int': 3521} |
| `windowRouterPssKb` | {'int': 3521} |
| `x11vncPssKb` | {'int': 3521} |
| `xfcePanelPssKb` | {'int': 3521} |
| `xfwm4PssKb` | {'int': 3521} |
| `xvfbPssKb` | {'int': 3521} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 732} |
| `kind` | {'str': 732} |
| `source` | {'str': 732} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3521 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
