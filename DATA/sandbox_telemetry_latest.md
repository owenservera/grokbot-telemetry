# sandbox_telemetry_parse — 2026-12-28 18:13:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=262436 lines=380
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 169 |
| `process_role_sample` | 169 |
| `store_fuse_start` | 34 |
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
| `chromeBrowserPssKb` | {'int': 169} |
| `chromeGpuPssKb` | {'int': 169} |
| `chromeOtherPssKb` | {'int': 169} |
| `chromeProcesses` | {'int': 169} |
| `chromeProfiles` | {'int': 169} |
| `chromeRendererMaxPssKb` | {'int': 169} |
| `chromeRendererPssKb` | {'int': 169} |
| `chromeRenderers` | {'int': 169} |
| `chromeTabs` | {'int': 169} |
| `chromeTabsProbedProfiles` | {'int': 169} |
| `chromeUtilityPssKb` | {'int': 169} |
| `desktopPssKb` | {'int': 169} |
| `hostPssKb` | {'int': 169} |
| `initMode` | {'str': 169} |
| `kind` | {'str': 169} |
| `memAvailableKb` | {'int': 169} |
| `memTotalKb` | {'int': 169} |
| `memoryTuning` | {'bool': 169} |
| `otherPssKb` | {'int': 169} |
| `processes` | {'int': 169} |
| `pssFallbackProcesses` | {'int': 169} |
| `pssShmemKb` | {'int': 169} |
| `shmemKb` | {'int': 169} |
| `systemdProcesses` | {'int': 169} |
| `systemdPssKb` | {'int': 169} |
| `tmpfsDevShmKb` | {'int': 169} |
| `tmpfsOtherKb` | {'int': 169} |
| `tmpfsRunKb` | {'int': 169} |
| `tmpfsRunUserKb` | {'int': 169} |
| `tmpfsTailnetKb` | {'int': 169} |
| `tmpfsTotalUsedKb` | {'int': 169} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 169} |
| `boundedLogPssKb` | {'int': 169} |
| `boxNodeOtherPssKb` | {'int': 169} |
| `boxSystemPssKb` | {'int': 169} |
| `cookiePersistPssKb` | {'int': 169} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 169} |
| `desktopOtherPssKb` | {'int': 169} |
| `egressTunnelPssKb` | {'int': 169} |
| `execDaemonPrimaryPssKb` | {'int': 169} |
| `execDaemonWindowProcesses` | {'int': 169} |
| `execDaemonWindowPssKb` | {'int': 169} |
| `exitWatchPssKb` | {'int': 169} |
| `kind` | {'str': 169} |
| `memoryTuning` | {'bool': 169} |
| `memoryWatchPssKb` | {'int': 169} |
| `picomPssKb` | {'int': 169} |
| `playwrightServerPssKb` | {'int': 169} |
| `playwrightWorkerPssKb` | {'int': 169} |
| `sandHostPssKb` | {'int': 169} |
| `sessionSyncPssKb` | {'int': 169} |
| `storeFusePssKb` | {'int': 169} |
| `supervisorPssKb` | {'int': 169} |
| `systemdJournaldPssKb` | {'int': 169} |
| `systemdOtherPssKb` | {'int': 169} |
| `trustAnchorsPssKb` | {'int': 169} |
| `uaGovernorPssKb` | {'int': 169} |
| `unrecognizedNodeProcesses` | {'int': 169} |
| `unrecognizedNodePssKb` | {'int': 169} |
| `unrecognizedOtherPssKb` | {'int': 169} |
| `webBotAuthPssKb` | {'int': 169} |
| `websockifyPssKb` | {'int': 169} |
| `windowRouterPssKb` | {'int': 169} |
| `x11vncPssKb` | {'int': 169} |
| `xfcePanelPssKb` | {'int': 169} |
| `xfwm4PssKb` | {'int': 169} |
| `xvfbPssKb` | {'int': 169} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 34} |
| `kind` | {'str': 34} |
| `source` | {'str': 34} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=169 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
