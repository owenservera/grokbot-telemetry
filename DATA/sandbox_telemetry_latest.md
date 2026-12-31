# sandbox_telemetry_parse — 2026-12-31 09:01:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4416470 lines=6286
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2850 |
| `process_role_sample` | 2850 |
| `store_fuse_start` | 574 |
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
| `chromeBrowserPssKb` | {'int': 2850} |
| `chromeGpuPssKb` | {'int': 2850} |
| `chromeOtherPssKb` | {'int': 2850} |
| `chromeProcesses` | {'int': 2850} |
| `chromeProfiles` | {'int': 2850} |
| `chromeRendererMaxPssKb` | {'int': 2850} |
| `chromeRendererPssKb` | {'int': 2850} |
| `chromeRenderers` | {'int': 2850} |
| `chromeTabs` | {'int': 2850} |
| `chromeTabsProbedProfiles` | {'int': 2850} |
| `chromeUtilityPssKb` | {'int': 2850} |
| `desktopPssKb` | {'int': 2850} |
| `hostPssKb` | {'int': 2850} |
| `initMode` | {'str': 2850} |
| `kind` | {'str': 2850} |
| `memAvailableKb` | {'int': 2850} |
| `memTotalKb` | {'int': 2850} |
| `memoryTuning` | {'bool': 2850} |
| `otherPssKb` | {'int': 2850} |
| `processes` | {'int': 2850} |
| `pssFallbackProcesses` | {'int': 2850} |
| `pssShmemKb` | {'int': 2850} |
| `shmemKb` | {'int': 2850} |
| `systemdProcesses` | {'int': 2850} |
| `systemdPssKb` | {'int': 2850} |
| `tmpfsDevShmKb` | {'int': 2850} |
| `tmpfsOtherKb` | {'int': 2850} |
| `tmpfsRunKb` | {'int': 2850} |
| `tmpfsRunUserKb` | {'int': 2850} |
| `tmpfsTailnetKb` | {'int': 2850} |
| `tmpfsTotalUsedKb` | {'int': 2850} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2850} |
| `boundedLogPssKb` | {'int': 2850} |
| `boxNodeOtherPssKb` | {'int': 2850} |
| `boxSystemPssKb` | {'int': 2850} |
| `cookiePersistPssKb` | {'int': 2850} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2850} |
| `desktopOtherPssKb` | {'int': 2850} |
| `egressTunnelPssKb` | {'int': 2850} |
| `execDaemonPrimaryPssKb` | {'int': 2850} |
| `execDaemonWindowProcesses` | {'int': 2850} |
| `execDaemonWindowPssKb` | {'int': 2850} |
| `exitWatchPssKb` | {'int': 2850} |
| `kind` | {'str': 2850} |
| `memoryTuning` | {'bool': 2850} |
| `memoryWatchPssKb` | {'int': 2850} |
| `picomPssKb` | {'int': 2850} |
| `playwrightServerPssKb` | {'int': 2850} |
| `playwrightWorkerPssKb` | {'int': 2850} |
| `sandHostPssKb` | {'int': 2850} |
| `sessionSyncPssKb` | {'int': 2850} |
| `storeFusePssKb` | {'int': 2850} |
| `supervisorPssKb` | {'int': 2850} |
| `systemdJournaldPssKb` | {'int': 2850} |
| `systemdOtherPssKb` | {'int': 2850} |
| `trustAnchorsPssKb` | {'int': 2850} |
| `uaGovernorPssKb` | {'int': 2850} |
| `unrecognizedNodeProcesses` | {'int': 2850} |
| `unrecognizedNodePssKb` | {'int': 2850} |
| `unrecognizedOtherPssKb` | {'int': 2850} |
| `webBotAuthPssKb` | {'int': 2850} |
| `websockifyPssKb` | {'int': 2850} |
| `windowRouterPssKb` | {'int': 2850} |
| `x11vncPssKb` | {'int': 2850} |
| `xfcePanelPssKb` | {'int': 2850} |
| `xfwm4PssKb` | {'int': 2850} |
| `xvfbPssKb` | {'int': 2850} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 574} |
| `kind` | {'str': 574} |
| `source` | {'str': 574} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2850 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
