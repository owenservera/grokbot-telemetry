# sandbox_telemetry_parse — 2027-01-01 06:32:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5803946 lines=8288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3744 |
| `process_role_sample` | 3744 |
| `store_fuse_start` | 788 |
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
| `chromeBrowserPssKb` | {'int': 3744} |
| `chromeGpuPssKb` | {'int': 3744} |
| `chromeOtherPssKb` | {'int': 3744} |
| `chromeProcesses` | {'int': 3744} |
| `chromeProfiles` | {'int': 3744} |
| `chromeRendererMaxPssKb` | {'int': 3744} |
| `chromeRendererPssKb` | {'int': 3744} |
| `chromeRenderers` | {'int': 3744} |
| `chromeTabs` | {'int': 3744} |
| `chromeTabsProbedProfiles` | {'int': 3744} |
| `chromeUtilityPssKb` | {'int': 3744} |
| `desktopPssKb` | {'int': 3744} |
| `hostPssKb` | {'int': 3744} |
| `initMode` | {'str': 3744} |
| `kind` | {'str': 3744} |
| `memAvailableKb` | {'int': 3744} |
| `memTotalKb` | {'int': 3744} |
| `memoryTuning` | {'bool': 3744} |
| `otherPssKb` | {'int': 3744} |
| `processes` | {'int': 3744} |
| `pssFallbackProcesses` | {'int': 3744} |
| `pssShmemKb` | {'int': 3744} |
| `shmemKb` | {'int': 3744} |
| `systemdProcesses` | {'int': 3744} |
| `systemdPssKb` | {'int': 3744} |
| `tmpfsDevShmKb` | {'int': 3744} |
| `tmpfsOtherKb` | {'int': 3744} |
| `tmpfsRunKb` | {'int': 3744} |
| `tmpfsRunUserKb` | {'int': 3744} |
| `tmpfsTailnetKb` | {'int': 3744} |
| `tmpfsTotalUsedKb` | {'int': 3744} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3744} |
| `boundedLogPssKb` | {'int': 3744} |
| `boxNodeOtherPssKb` | {'int': 3744} |
| `boxSystemPssKb` | {'int': 3744} |
| `cookiePersistPssKb` | {'int': 3744} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3744} |
| `desktopOtherPssKb` | {'int': 3744} |
| `egressTunnelPssKb` | {'int': 3744} |
| `execDaemonPrimaryPssKb` | {'int': 3744} |
| `execDaemonWindowProcesses` | {'int': 3744} |
| `execDaemonWindowPssKb` | {'int': 3744} |
| `exitWatchPssKb` | {'int': 3744} |
| `kind` | {'str': 3744} |
| `memoryTuning` | {'bool': 3744} |
| `memoryWatchPssKb` | {'int': 3744} |
| `picomPssKb` | {'int': 3744} |
| `playwrightServerPssKb` | {'int': 3744} |
| `playwrightWorkerPssKb` | {'int': 3744} |
| `sandHostPssKb` | {'int': 3744} |
| `sessionSyncPssKb` | {'int': 3744} |
| `storeFusePssKb` | {'int': 3744} |
| `supervisorPssKb` | {'int': 3744} |
| `systemdJournaldPssKb` | {'int': 3744} |
| `systemdOtherPssKb` | {'int': 3744} |
| `trustAnchorsPssKb` | {'int': 3744} |
| `uaGovernorPssKb` | {'int': 3744} |
| `unrecognizedNodeProcesses` | {'int': 3744} |
| `unrecognizedNodePssKb` | {'int': 3744} |
| `unrecognizedOtherPssKb` | {'int': 3744} |
| `webBotAuthPssKb` | {'int': 3744} |
| `websockifyPssKb` | {'int': 3744} |
| `windowRouterPssKb` | {'int': 3744} |
| `x11vncPssKb` | {'int': 3744} |
| `xfcePanelPssKb` | {'int': 3744} |
| `xfwm4PssKb` | {'int': 3744} |
| `xvfbPssKb` | {'int': 3744} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 788} |
| `kind` | {'str': 788} |
| `source` | {'str': 788} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3744 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
