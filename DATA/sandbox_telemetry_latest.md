# sandbox_telemetry_parse — 2026-12-30 22:02:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3723081 lines=5291
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2403 |
| `process_role_sample` | 2403 |
| `store_fuse_start` | 473 |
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
| `chromeBrowserPssKb` | {'int': 2403} |
| `chromeGpuPssKb` | {'int': 2403} |
| `chromeOtherPssKb` | {'int': 2403} |
| `chromeProcesses` | {'int': 2403} |
| `chromeProfiles` | {'int': 2403} |
| `chromeRendererMaxPssKb` | {'int': 2403} |
| `chromeRendererPssKb` | {'int': 2403} |
| `chromeRenderers` | {'int': 2403} |
| `chromeTabs` | {'int': 2403} |
| `chromeTabsProbedProfiles` | {'int': 2403} |
| `chromeUtilityPssKb` | {'int': 2403} |
| `desktopPssKb` | {'int': 2403} |
| `hostPssKb` | {'int': 2403} |
| `initMode` | {'str': 2403} |
| `kind` | {'str': 2403} |
| `memAvailableKb` | {'int': 2403} |
| `memTotalKb` | {'int': 2403} |
| `memoryTuning` | {'bool': 2403} |
| `otherPssKb` | {'int': 2403} |
| `processes` | {'int': 2403} |
| `pssFallbackProcesses` | {'int': 2403} |
| `pssShmemKb` | {'int': 2403} |
| `shmemKb` | {'int': 2403} |
| `systemdProcesses` | {'int': 2403} |
| `systemdPssKb` | {'int': 2403} |
| `tmpfsDevShmKb` | {'int': 2403} |
| `tmpfsOtherKb` | {'int': 2403} |
| `tmpfsRunKb` | {'int': 2403} |
| `tmpfsRunUserKb` | {'int': 2403} |
| `tmpfsTailnetKb` | {'int': 2403} |
| `tmpfsTotalUsedKb` | {'int': 2403} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2403} |
| `boundedLogPssKb` | {'int': 2403} |
| `boxNodeOtherPssKb` | {'int': 2403} |
| `boxSystemPssKb` | {'int': 2403} |
| `cookiePersistPssKb` | {'int': 2403} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2403} |
| `desktopOtherPssKb` | {'int': 2403} |
| `egressTunnelPssKb` | {'int': 2403} |
| `execDaemonPrimaryPssKb` | {'int': 2403} |
| `execDaemonWindowProcesses` | {'int': 2403} |
| `execDaemonWindowPssKb` | {'int': 2403} |
| `exitWatchPssKb` | {'int': 2403} |
| `kind` | {'str': 2403} |
| `memoryTuning` | {'bool': 2403} |
| `memoryWatchPssKb` | {'int': 2403} |
| `picomPssKb` | {'int': 2403} |
| `playwrightServerPssKb` | {'int': 2403} |
| `playwrightWorkerPssKb` | {'int': 2403} |
| `sandHostPssKb` | {'int': 2403} |
| `sessionSyncPssKb` | {'int': 2403} |
| `storeFusePssKb` | {'int': 2403} |
| `supervisorPssKb` | {'int': 2403} |
| `systemdJournaldPssKb` | {'int': 2403} |
| `systemdOtherPssKb` | {'int': 2403} |
| `trustAnchorsPssKb` | {'int': 2403} |
| `uaGovernorPssKb` | {'int': 2403} |
| `unrecognizedNodeProcesses` | {'int': 2403} |
| `unrecognizedNodePssKb` | {'int': 2403} |
| `unrecognizedOtherPssKb` | {'int': 2403} |
| `webBotAuthPssKb` | {'int': 2403} |
| `websockifyPssKb` | {'int': 2403} |
| `windowRouterPssKb` | {'int': 2403} |
| `x11vncPssKb` | {'int': 2403} |
| `xfcePanelPssKb` | {'int': 2403} |
| `xfwm4PssKb` | {'int': 2403} |
| `xvfbPssKb` | {'int': 2403} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 473} |
| `kind` | {'str': 473} |
| `source` | {'str': 473} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2403 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
