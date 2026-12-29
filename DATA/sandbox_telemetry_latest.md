# sandbox_telemetry_parse — 2026-12-29 21:13:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2073159 lines=2948
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1338 |
| `process_role_sample` | 1338 |
| `store_fuse_start` | 264 |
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
| `chromeBrowserPssKb` | {'int': 1338} |
| `chromeGpuPssKb` | {'int': 1338} |
| `chromeOtherPssKb` | {'int': 1338} |
| `chromeProcesses` | {'int': 1338} |
| `chromeProfiles` | {'int': 1338} |
| `chromeRendererMaxPssKb` | {'int': 1338} |
| `chromeRendererPssKb` | {'int': 1338} |
| `chromeRenderers` | {'int': 1338} |
| `chromeTabs` | {'int': 1338} |
| `chromeTabsProbedProfiles` | {'int': 1338} |
| `chromeUtilityPssKb` | {'int': 1338} |
| `desktopPssKb` | {'int': 1338} |
| `hostPssKb` | {'int': 1338} |
| `initMode` | {'str': 1338} |
| `kind` | {'str': 1338} |
| `memAvailableKb` | {'int': 1338} |
| `memTotalKb` | {'int': 1338} |
| `memoryTuning` | {'bool': 1338} |
| `otherPssKb` | {'int': 1338} |
| `processes` | {'int': 1338} |
| `pssFallbackProcesses` | {'int': 1338} |
| `pssShmemKb` | {'int': 1338} |
| `shmemKb` | {'int': 1338} |
| `systemdProcesses` | {'int': 1338} |
| `systemdPssKb` | {'int': 1338} |
| `tmpfsDevShmKb` | {'int': 1338} |
| `tmpfsOtherKb` | {'int': 1338} |
| `tmpfsRunKb` | {'int': 1338} |
| `tmpfsRunUserKb` | {'int': 1338} |
| `tmpfsTailnetKb` | {'int': 1338} |
| `tmpfsTotalUsedKb` | {'int': 1338} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1338} |
| `boundedLogPssKb` | {'int': 1338} |
| `boxNodeOtherPssKb` | {'int': 1338} |
| `boxSystemPssKb` | {'int': 1338} |
| `cookiePersistPssKb` | {'int': 1338} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1338} |
| `desktopOtherPssKb` | {'int': 1338} |
| `egressTunnelPssKb` | {'int': 1338} |
| `execDaemonPrimaryPssKb` | {'int': 1338} |
| `execDaemonWindowProcesses` | {'int': 1338} |
| `execDaemonWindowPssKb` | {'int': 1338} |
| `exitWatchPssKb` | {'int': 1338} |
| `kind` | {'str': 1338} |
| `memoryTuning` | {'bool': 1338} |
| `memoryWatchPssKb` | {'int': 1338} |
| `picomPssKb` | {'int': 1338} |
| `playwrightServerPssKb` | {'int': 1338} |
| `playwrightWorkerPssKb` | {'int': 1338} |
| `sandHostPssKb` | {'int': 1338} |
| `sessionSyncPssKb` | {'int': 1338} |
| `storeFusePssKb` | {'int': 1338} |
| `supervisorPssKb` | {'int': 1338} |
| `systemdJournaldPssKb` | {'int': 1338} |
| `systemdOtherPssKb` | {'int': 1338} |
| `trustAnchorsPssKb` | {'int': 1338} |
| `uaGovernorPssKb` | {'int': 1338} |
| `unrecognizedNodeProcesses` | {'int': 1338} |
| `unrecognizedNodePssKb` | {'int': 1338} |
| `unrecognizedOtherPssKb` | {'int': 1338} |
| `webBotAuthPssKb` | {'int': 1338} |
| `websockifyPssKb` | {'int': 1338} |
| `windowRouterPssKb` | {'int': 1338} |
| `x11vncPssKb` | {'int': 1338} |
| `xfcePanelPssKb` | {'int': 1338} |
| `xfwm4PssKb` | {'int': 1338} |
| `xvfbPssKb` | {'int': 1338} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 264} |
| `kind` | {'str': 264} |
| `source` | {'str': 264} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1338 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
