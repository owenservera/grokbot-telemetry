# sandbox_telemetry_parse — 2026-12-30 11:20:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3011542 lines=4276
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1944 |
| `process_role_sample` | 1944 |
| `store_fuse_start` | 380 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1944} |
| `chromeGpuPssKb` | {'int': 1944} |
| `chromeOtherPssKb` | {'int': 1944} |
| `chromeProcesses` | {'int': 1944} |
| `chromeProfiles` | {'int': 1944} |
| `chromeRendererMaxPssKb` | {'int': 1944} |
| `chromeRendererPssKb` | {'int': 1944} |
| `chromeRenderers` | {'int': 1944} |
| `chromeTabs` | {'int': 1944} |
| `chromeTabsProbedProfiles` | {'int': 1944} |
| `chromeUtilityPssKb` | {'int': 1944} |
| `desktopPssKb` | {'int': 1944} |
| `hostPssKb` | {'int': 1944} |
| `initMode` | {'str': 1944} |
| `kind` | {'str': 1944} |
| `memAvailableKb` | {'int': 1944} |
| `memTotalKb` | {'int': 1944} |
| `memoryTuning` | {'bool': 1944} |
| `otherPssKb` | {'int': 1944} |
| `processes` | {'int': 1944} |
| `pssFallbackProcesses` | {'int': 1944} |
| `pssShmemKb` | {'int': 1944} |
| `shmemKb` | {'int': 1944} |
| `systemdProcesses` | {'int': 1944} |
| `systemdPssKb` | {'int': 1944} |
| `tmpfsDevShmKb` | {'int': 1944} |
| `tmpfsOtherKb` | {'int': 1944} |
| `tmpfsRunKb` | {'int': 1944} |
| `tmpfsRunUserKb` | {'int': 1944} |
| `tmpfsTailnetKb` | {'int': 1944} |
| `tmpfsTotalUsedKb` | {'int': 1944} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1944} |
| `boundedLogPssKb` | {'int': 1944} |
| `boxNodeOtherPssKb` | {'int': 1944} |
| `boxSystemPssKb` | {'int': 1944} |
| `cookiePersistPssKb` | {'int': 1944} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1944} |
| `desktopOtherPssKb` | {'int': 1944} |
| `egressTunnelPssKb` | {'int': 1944} |
| `execDaemonPrimaryPssKb` | {'int': 1944} |
| `execDaemonWindowProcesses` | {'int': 1944} |
| `execDaemonWindowPssKb` | {'int': 1944} |
| `exitWatchPssKb` | {'int': 1944} |
| `kind` | {'str': 1944} |
| `memoryTuning` | {'bool': 1944} |
| `memoryWatchPssKb` | {'int': 1944} |
| `picomPssKb` | {'int': 1944} |
| `playwrightServerPssKb` | {'int': 1944} |
| `playwrightWorkerPssKb` | {'int': 1944} |
| `sandHostPssKb` | {'int': 1944} |
| `sessionSyncPssKb` | {'int': 1944} |
| `storeFusePssKb` | {'int': 1944} |
| `supervisorPssKb` | {'int': 1944} |
| `systemdJournaldPssKb` | {'int': 1944} |
| `systemdOtherPssKb` | {'int': 1944} |
| `trustAnchorsPssKb` | {'int': 1944} |
| `uaGovernorPssKb` | {'int': 1944} |
| `unrecognizedNodeProcesses` | {'int': 1944} |
| `unrecognizedNodePssKb` | {'int': 1944} |
| `unrecognizedOtherPssKb` | {'int': 1944} |
| `webBotAuthPssKb` | {'int': 1944} |
| `websockifyPssKb` | {'int': 1944} |
| `windowRouterPssKb` | {'int': 1944} |
| `x11vncPssKb` | {'int': 1944} |
| `xfcePanelPssKb` | {'int': 1944} |
| `xfwm4PssKb` | {'int': 1944} |
| `xvfbPssKb` | {'int': 1944} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 380} |
| `kind` | {'str': 380} |
| `source` | {'str': 380} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1944 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
