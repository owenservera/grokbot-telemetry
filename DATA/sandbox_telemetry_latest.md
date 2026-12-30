# sandbox_telemetry_parse — 2026-12-30 11:16:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3005328 lines=4267
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1940 |
| `process_role_sample` | 1940 |
| `store_fuse_start` | 379 |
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
| `chromeBrowserPssKb` | {'int': 1940} |
| `chromeGpuPssKb` | {'int': 1940} |
| `chromeOtherPssKb` | {'int': 1940} |
| `chromeProcesses` | {'int': 1940} |
| `chromeProfiles` | {'int': 1940} |
| `chromeRendererMaxPssKb` | {'int': 1940} |
| `chromeRendererPssKb` | {'int': 1940} |
| `chromeRenderers` | {'int': 1940} |
| `chromeTabs` | {'int': 1940} |
| `chromeTabsProbedProfiles` | {'int': 1940} |
| `chromeUtilityPssKb` | {'int': 1940} |
| `desktopPssKb` | {'int': 1940} |
| `hostPssKb` | {'int': 1940} |
| `initMode` | {'str': 1940} |
| `kind` | {'str': 1940} |
| `memAvailableKb` | {'int': 1940} |
| `memTotalKb` | {'int': 1940} |
| `memoryTuning` | {'bool': 1940} |
| `otherPssKb` | {'int': 1940} |
| `processes` | {'int': 1940} |
| `pssFallbackProcesses` | {'int': 1940} |
| `pssShmemKb` | {'int': 1940} |
| `shmemKb` | {'int': 1940} |
| `systemdProcesses` | {'int': 1940} |
| `systemdPssKb` | {'int': 1940} |
| `tmpfsDevShmKb` | {'int': 1940} |
| `tmpfsOtherKb` | {'int': 1940} |
| `tmpfsRunKb` | {'int': 1940} |
| `tmpfsRunUserKb` | {'int': 1940} |
| `tmpfsTailnetKb` | {'int': 1940} |
| `tmpfsTotalUsedKb` | {'int': 1940} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1940} |
| `boundedLogPssKb` | {'int': 1940} |
| `boxNodeOtherPssKb` | {'int': 1940} |
| `boxSystemPssKb` | {'int': 1940} |
| `cookiePersistPssKb` | {'int': 1940} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1940} |
| `desktopOtherPssKb` | {'int': 1940} |
| `egressTunnelPssKb` | {'int': 1940} |
| `execDaemonPrimaryPssKb` | {'int': 1940} |
| `execDaemonWindowProcesses` | {'int': 1940} |
| `execDaemonWindowPssKb` | {'int': 1940} |
| `exitWatchPssKb` | {'int': 1940} |
| `kind` | {'str': 1940} |
| `memoryTuning` | {'bool': 1940} |
| `memoryWatchPssKb` | {'int': 1940} |
| `picomPssKb` | {'int': 1940} |
| `playwrightServerPssKb` | {'int': 1940} |
| `playwrightWorkerPssKb` | {'int': 1940} |
| `sandHostPssKb` | {'int': 1940} |
| `sessionSyncPssKb` | {'int': 1940} |
| `storeFusePssKb` | {'int': 1940} |
| `supervisorPssKb` | {'int': 1940} |
| `systemdJournaldPssKb` | {'int': 1940} |
| `systemdOtherPssKb` | {'int': 1940} |
| `trustAnchorsPssKb` | {'int': 1940} |
| `uaGovernorPssKb` | {'int': 1940} |
| `unrecognizedNodeProcesses` | {'int': 1940} |
| `unrecognizedNodePssKb` | {'int': 1940} |
| `unrecognizedOtherPssKb` | {'int': 1940} |
| `webBotAuthPssKb` | {'int': 1940} |
| `websockifyPssKb` | {'int': 1940} |
| `windowRouterPssKb` | {'int': 1940} |
| `x11vncPssKb` | {'int': 1940} |
| `xfcePanelPssKb` | {'int': 1940} |
| `xfwm4PssKb` | {'int': 1940} |
| `xvfbPssKb` | {'int': 1940} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 379} |
| `kind` | {'str': 379} |
| `source` | {'str': 379} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1940 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
