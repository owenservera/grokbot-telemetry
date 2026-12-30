# sandbox_telemetry_parse — 2026-12-30 20:56:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3637887 lines=5170
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2348 |
| `process_role_sample` | 2348 |
| `store_fuse_start` | 464 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2348} |
| `chromeGpuPssKb` | {'int': 2348} |
| `chromeOtherPssKb` | {'int': 2348} |
| `chromeProcesses` | {'int': 2348} |
| `chromeProfiles` | {'int': 2348} |
| `chromeRendererMaxPssKb` | {'int': 2348} |
| `chromeRendererPssKb` | {'int': 2348} |
| `chromeRenderers` | {'int': 2348} |
| `chromeTabs` | {'int': 2348} |
| `chromeTabsProbedProfiles` | {'int': 2348} |
| `chromeUtilityPssKb` | {'int': 2348} |
| `desktopPssKb` | {'int': 2348} |
| `hostPssKb` | {'int': 2348} |
| `initMode` | {'str': 2348} |
| `kind` | {'str': 2348} |
| `memAvailableKb` | {'int': 2348} |
| `memTotalKb` | {'int': 2348} |
| `memoryTuning` | {'bool': 2348} |
| `otherPssKb` | {'int': 2348} |
| `processes` | {'int': 2348} |
| `pssFallbackProcesses` | {'int': 2348} |
| `pssShmemKb` | {'int': 2348} |
| `shmemKb` | {'int': 2348} |
| `systemdProcesses` | {'int': 2348} |
| `systemdPssKb` | {'int': 2348} |
| `tmpfsDevShmKb` | {'int': 2348} |
| `tmpfsOtherKb` | {'int': 2348} |
| `tmpfsRunKb` | {'int': 2348} |
| `tmpfsRunUserKb` | {'int': 2348} |
| `tmpfsTailnetKb` | {'int': 2348} |
| `tmpfsTotalUsedKb` | {'int': 2348} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2348} |
| `boundedLogPssKb` | {'int': 2348} |
| `boxNodeOtherPssKb` | {'int': 2348} |
| `boxSystemPssKb` | {'int': 2348} |
| `cookiePersistPssKb` | {'int': 2348} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2348} |
| `desktopOtherPssKb` | {'int': 2348} |
| `egressTunnelPssKb` | {'int': 2348} |
| `execDaemonPrimaryPssKb` | {'int': 2348} |
| `execDaemonWindowProcesses` | {'int': 2348} |
| `execDaemonWindowPssKb` | {'int': 2348} |
| `exitWatchPssKb` | {'int': 2348} |
| `kind` | {'str': 2348} |
| `memoryTuning` | {'bool': 2348} |
| `memoryWatchPssKb` | {'int': 2348} |
| `picomPssKb` | {'int': 2348} |
| `playwrightServerPssKb` | {'int': 2348} |
| `playwrightWorkerPssKb` | {'int': 2348} |
| `sandHostPssKb` | {'int': 2348} |
| `sessionSyncPssKb` | {'int': 2348} |
| `storeFusePssKb` | {'int': 2348} |
| `supervisorPssKb` | {'int': 2348} |
| `systemdJournaldPssKb` | {'int': 2348} |
| `systemdOtherPssKb` | {'int': 2348} |
| `trustAnchorsPssKb` | {'int': 2348} |
| `uaGovernorPssKb` | {'int': 2348} |
| `unrecognizedNodeProcesses` | {'int': 2348} |
| `unrecognizedNodePssKb` | {'int': 2348} |
| `unrecognizedOtherPssKb` | {'int': 2348} |
| `webBotAuthPssKb` | {'int': 2348} |
| `websockifyPssKb` | {'int': 2348} |
| `windowRouterPssKb` | {'int': 2348} |
| `x11vncPssKb` | {'int': 2348} |
| `xfcePanelPssKb` | {'int': 2348} |
| `xfwm4PssKb` | {'int': 2348} |
| `xvfbPssKb` | {'int': 2348} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 464} |
| `kind` | {'str': 464} |
| `source` | {'str': 464} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2348 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
