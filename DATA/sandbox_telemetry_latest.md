# sandbox_telemetry_parse — 2026-12-28 17:30:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=218948 lines=316
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 141 |
| `process_role_sample` | 141 |
| `store_fuse_start` | 26 |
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
| `chromeBrowserPssKb` | {'int': 141} |
| `chromeGpuPssKb` | {'int': 141} |
| `chromeOtherPssKb` | {'int': 141} |
| `chromeProcesses` | {'int': 141} |
| `chromeProfiles` | {'int': 141} |
| `chromeRendererMaxPssKb` | {'int': 141} |
| `chromeRendererPssKb` | {'int': 141} |
| `chromeRenderers` | {'int': 141} |
| `chromeTabs` | {'int': 141} |
| `chromeTabsProbedProfiles` | {'int': 141} |
| `chromeUtilityPssKb` | {'int': 141} |
| `desktopPssKb` | {'int': 141} |
| `hostPssKb` | {'int': 141} |
| `initMode` | {'str': 141} |
| `kind` | {'str': 141} |
| `memAvailableKb` | {'int': 141} |
| `memTotalKb` | {'int': 141} |
| `memoryTuning` | {'bool': 141} |
| `otherPssKb` | {'int': 141} |
| `processes` | {'int': 141} |
| `pssFallbackProcesses` | {'int': 141} |
| `pssShmemKb` | {'int': 141} |
| `shmemKb` | {'int': 141} |
| `systemdProcesses` | {'int': 141} |
| `systemdPssKb` | {'int': 141} |
| `tmpfsDevShmKb` | {'int': 141} |
| `tmpfsOtherKb` | {'int': 141} |
| `tmpfsRunKb` | {'int': 141} |
| `tmpfsRunUserKb` | {'int': 141} |
| `tmpfsTailnetKb` | {'int': 141} |
| `tmpfsTotalUsedKb` | {'int': 141} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 141} |
| `boundedLogPssKb` | {'int': 141} |
| `boxNodeOtherPssKb` | {'int': 141} |
| `boxSystemPssKb` | {'int': 141} |
| `cookiePersistPssKb` | {'int': 141} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 141} |
| `desktopOtherPssKb` | {'int': 141} |
| `egressTunnelPssKb` | {'int': 141} |
| `execDaemonPrimaryPssKb` | {'int': 141} |
| `execDaemonWindowProcesses` | {'int': 141} |
| `execDaemonWindowPssKb` | {'int': 141} |
| `exitWatchPssKb` | {'int': 141} |
| `kind` | {'str': 141} |
| `memoryTuning` | {'bool': 141} |
| `memoryWatchPssKb` | {'int': 141} |
| `picomPssKb` | {'int': 141} |
| `playwrightServerPssKb` | {'int': 141} |
| `playwrightWorkerPssKb` | {'int': 141} |
| `sandHostPssKb` | {'int': 141} |
| `sessionSyncPssKb` | {'int': 141} |
| `storeFusePssKb` | {'int': 141} |
| `supervisorPssKb` | {'int': 141} |
| `systemdJournaldPssKb` | {'int': 141} |
| `systemdOtherPssKb` | {'int': 141} |
| `trustAnchorsPssKb` | {'int': 141} |
| `uaGovernorPssKb` | {'int': 141} |
| `unrecognizedNodeProcesses` | {'int': 141} |
| `unrecognizedNodePssKb` | {'int': 141} |
| `unrecognizedOtherPssKb` | {'int': 141} |
| `webBotAuthPssKb` | {'int': 141} |
| `websockifyPssKb` | {'int': 141} |
| `windowRouterPssKb` | {'int': 141} |
| `x11vncPssKb` | {'int': 141} |
| `xfcePanelPssKb` | {'int': 141} |
| `xfwm4PssKb` | {'int': 141} |
| `xvfbPssKb` | {'int': 141} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 26} |
| `kind` | {'str': 26} |
| `source` | {'str': 26} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=141 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
