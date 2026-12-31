# sandbox_telemetry_parse — 2026-12-31 22:06:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5253163 lines=7495
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3389 |
| `process_role_sample` | 3389 |
| `store_fuse_start` | 705 |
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
| `chromeBrowserPssKb` | {'int': 3389} |
| `chromeGpuPssKb` | {'int': 3389} |
| `chromeOtherPssKb` | {'int': 3389} |
| `chromeProcesses` | {'int': 3389} |
| `chromeProfiles` | {'int': 3389} |
| `chromeRendererMaxPssKb` | {'int': 3389} |
| `chromeRendererPssKb` | {'int': 3389} |
| `chromeRenderers` | {'int': 3389} |
| `chromeTabs` | {'int': 3389} |
| `chromeTabsProbedProfiles` | {'int': 3389} |
| `chromeUtilityPssKb` | {'int': 3389} |
| `desktopPssKb` | {'int': 3389} |
| `hostPssKb` | {'int': 3389} |
| `initMode` | {'str': 3389} |
| `kind` | {'str': 3389} |
| `memAvailableKb` | {'int': 3389} |
| `memTotalKb` | {'int': 3389} |
| `memoryTuning` | {'bool': 3389} |
| `otherPssKb` | {'int': 3389} |
| `processes` | {'int': 3389} |
| `pssFallbackProcesses` | {'int': 3389} |
| `pssShmemKb` | {'int': 3389} |
| `shmemKb` | {'int': 3389} |
| `systemdProcesses` | {'int': 3389} |
| `systemdPssKb` | {'int': 3389} |
| `tmpfsDevShmKb` | {'int': 3389} |
| `tmpfsOtherKb` | {'int': 3389} |
| `tmpfsRunKb` | {'int': 3389} |
| `tmpfsRunUserKb` | {'int': 3389} |
| `tmpfsTailnetKb` | {'int': 3389} |
| `tmpfsTotalUsedKb` | {'int': 3389} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3389} |
| `boundedLogPssKb` | {'int': 3389} |
| `boxNodeOtherPssKb` | {'int': 3389} |
| `boxSystemPssKb` | {'int': 3389} |
| `cookiePersistPssKb` | {'int': 3389} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3389} |
| `desktopOtherPssKb` | {'int': 3389} |
| `egressTunnelPssKb` | {'int': 3389} |
| `execDaemonPrimaryPssKb` | {'int': 3389} |
| `execDaemonWindowProcesses` | {'int': 3389} |
| `execDaemonWindowPssKb` | {'int': 3389} |
| `exitWatchPssKb` | {'int': 3389} |
| `kind` | {'str': 3389} |
| `memoryTuning` | {'bool': 3389} |
| `memoryWatchPssKb` | {'int': 3389} |
| `picomPssKb` | {'int': 3389} |
| `playwrightServerPssKb` | {'int': 3389} |
| `playwrightWorkerPssKb` | {'int': 3389} |
| `sandHostPssKb` | {'int': 3389} |
| `sessionSyncPssKb` | {'int': 3389} |
| `storeFusePssKb` | {'int': 3389} |
| `supervisorPssKb` | {'int': 3389} |
| `systemdJournaldPssKb` | {'int': 3389} |
| `systemdOtherPssKb` | {'int': 3389} |
| `trustAnchorsPssKb` | {'int': 3389} |
| `uaGovernorPssKb` | {'int': 3389} |
| `unrecognizedNodeProcesses` | {'int': 3389} |
| `unrecognizedNodePssKb` | {'int': 3389} |
| `unrecognizedOtherPssKb` | {'int': 3389} |
| `webBotAuthPssKb` | {'int': 3389} |
| `websockifyPssKb` | {'int': 3389} |
| `windowRouterPssKb` | {'int': 3389} |
| `x11vncPssKb` | {'int': 3389} |
| `xfcePanelPssKb` | {'int': 3389} |
| `xfwm4PssKb` | {'int': 3389} |
| `xvfbPssKb` | {'int': 3389} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 705} |
| `kind` | {'str': 705} |
| `source` | {'str': 705} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3389 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
