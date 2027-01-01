# sandbox_telemetry_parse — 2027-01-01 22:10:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6799826 lines=9718
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4386 |
| `process_role_sample` | 4386 |
| `store_fuse_start` | 934 |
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
| `chromeBrowserPssKb` | {'int': 4386} |
| `chromeGpuPssKb` | {'int': 4386} |
| `chromeOtherPssKb` | {'int': 4386} |
| `chromeProcesses` | {'int': 4386} |
| `chromeProfiles` | {'int': 4386} |
| `chromeRendererMaxPssKb` | {'int': 4386} |
| `chromeRendererPssKb` | {'int': 4386} |
| `chromeRenderers` | {'int': 4386} |
| `chromeTabs` | {'int': 4386} |
| `chromeTabsProbedProfiles` | {'int': 4386} |
| `chromeUtilityPssKb` | {'int': 4386} |
| `desktopPssKb` | {'int': 4386} |
| `hostPssKb` | {'int': 4386} |
| `initMode` | {'str': 4386} |
| `kind` | {'str': 4386} |
| `memAvailableKb` | {'int': 4386} |
| `memTotalKb` | {'int': 4386} |
| `memoryTuning` | {'bool': 4386} |
| `otherPssKb` | {'int': 4386} |
| `processes` | {'int': 4386} |
| `pssFallbackProcesses` | {'int': 4386} |
| `pssShmemKb` | {'int': 4386} |
| `shmemKb` | {'int': 4386} |
| `systemdProcesses` | {'int': 4386} |
| `systemdPssKb` | {'int': 4386} |
| `tmpfsDevShmKb` | {'int': 4386} |
| `tmpfsOtherKb` | {'int': 4386} |
| `tmpfsRunKb` | {'int': 4386} |
| `tmpfsRunUserKb` | {'int': 4386} |
| `tmpfsTailnetKb` | {'int': 4386} |
| `tmpfsTotalUsedKb` | {'int': 4386} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4386} |
| `boundedLogPssKb` | {'int': 4386} |
| `boxNodeOtherPssKb` | {'int': 4386} |
| `boxSystemPssKb` | {'int': 4386} |
| `cookiePersistPssKb` | {'int': 4386} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4386} |
| `desktopOtherPssKb` | {'int': 4386} |
| `egressTunnelPssKb` | {'int': 4386} |
| `execDaemonPrimaryPssKb` | {'int': 4386} |
| `execDaemonWindowProcesses` | {'int': 4386} |
| `execDaemonWindowPssKb` | {'int': 4386} |
| `exitWatchPssKb` | {'int': 4386} |
| `kind` | {'str': 4386} |
| `memoryTuning` | {'bool': 4386} |
| `memoryWatchPssKb` | {'int': 4386} |
| `picomPssKb` | {'int': 4386} |
| `playwrightServerPssKb` | {'int': 4386} |
| `playwrightWorkerPssKb` | {'int': 4386} |
| `sandHostPssKb` | {'int': 4386} |
| `sessionSyncPssKb` | {'int': 4386} |
| `storeFusePssKb` | {'int': 4386} |
| `supervisorPssKb` | {'int': 4386} |
| `systemdJournaldPssKb` | {'int': 4386} |
| `systemdOtherPssKb` | {'int': 4386} |
| `trustAnchorsPssKb` | {'int': 4386} |
| `uaGovernorPssKb` | {'int': 4386} |
| `unrecognizedNodeProcesses` | {'int': 4386} |
| `unrecognizedNodePssKb` | {'int': 4386} |
| `unrecognizedOtherPssKb` | {'int': 4386} |
| `webBotAuthPssKb` | {'int': 4386} |
| `websockifyPssKb` | {'int': 4386} |
| `windowRouterPssKb` | {'int': 4386} |
| `x11vncPssKb` | {'int': 4386} |
| `xfcePanelPssKb` | {'int': 4386} |
| `xfwm4PssKb` | {'int': 4386} |
| `xvfbPssKb` | {'int': 4386} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 934} |
| `kind` | {'str': 934} |
| `source` | {'str': 934} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4386 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
