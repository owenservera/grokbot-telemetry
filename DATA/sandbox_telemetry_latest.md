# sandbox_telemetry_parse — 2026-12-30 02:19:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2410642 lines=3425
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1556 |
| `process_role_sample` | 1556 |
| `store_fuse_start` | 305 |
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
| `chromeBrowserPssKb` | {'int': 1556} |
| `chromeGpuPssKb` | {'int': 1556} |
| `chromeOtherPssKb` | {'int': 1556} |
| `chromeProcesses` | {'int': 1556} |
| `chromeProfiles` | {'int': 1556} |
| `chromeRendererMaxPssKb` | {'int': 1556} |
| `chromeRendererPssKb` | {'int': 1556} |
| `chromeRenderers` | {'int': 1556} |
| `chromeTabs` | {'int': 1556} |
| `chromeTabsProbedProfiles` | {'int': 1556} |
| `chromeUtilityPssKb` | {'int': 1556} |
| `desktopPssKb` | {'int': 1556} |
| `hostPssKb` | {'int': 1556} |
| `initMode` | {'str': 1556} |
| `kind` | {'str': 1556} |
| `memAvailableKb` | {'int': 1556} |
| `memTotalKb` | {'int': 1556} |
| `memoryTuning` | {'bool': 1556} |
| `otherPssKb` | {'int': 1556} |
| `processes` | {'int': 1556} |
| `pssFallbackProcesses` | {'int': 1556} |
| `pssShmemKb` | {'int': 1556} |
| `shmemKb` | {'int': 1556} |
| `systemdProcesses` | {'int': 1556} |
| `systemdPssKb` | {'int': 1556} |
| `tmpfsDevShmKb` | {'int': 1556} |
| `tmpfsOtherKb` | {'int': 1556} |
| `tmpfsRunKb` | {'int': 1556} |
| `tmpfsRunUserKb` | {'int': 1556} |
| `tmpfsTailnetKb` | {'int': 1556} |
| `tmpfsTotalUsedKb` | {'int': 1556} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1556} |
| `boundedLogPssKb` | {'int': 1556} |
| `boxNodeOtherPssKb` | {'int': 1556} |
| `boxSystemPssKb` | {'int': 1556} |
| `cookiePersistPssKb` | {'int': 1556} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1556} |
| `desktopOtherPssKb` | {'int': 1556} |
| `egressTunnelPssKb` | {'int': 1556} |
| `execDaemonPrimaryPssKb` | {'int': 1556} |
| `execDaemonWindowProcesses` | {'int': 1556} |
| `execDaemonWindowPssKb` | {'int': 1556} |
| `exitWatchPssKb` | {'int': 1556} |
| `kind` | {'str': 1556} |
| `memoryTuning` | {'bool': 1556} |
| `memoryWatchPssKb` | {'int': 1556} |
| `picomPssKb` | {'int': 1556} |
| `playwrightServerPssKb` | {'int': 1556} |
| `playwrightWorkerPssKb` | {'int': 1556} |
| `sandHostPssKb` | {'int': 1556} |
| `sessionSyncPssKb` | {'int': 1556} |
| `storeFusePssKb` | {'int': 1556} |
| `supervisorPssKb` | {'int': 1556} |
| `systemdJournaldPssKb` | {'int': 1556} |
| `systemdOtherPssKb` | {'int': 1556} |
| `trustAnchorsPssKb` | {'int': 1556} |
| `uaGovernorPssKb` | {'int': 1556} |
| `unrecognizedNodeProcesses` | {'int': 1556} |
| `unrecognizedNodePssKb` | {'int': 1556} |
| `unrecognizedOtherPssKb` | {'int': 1556} |
| `webBotAuthPssKb` | {'int': 1556} |
| `websockifyPssKb` | {'int': 1556} |
| `windowRouterPssKb` | {'int': 1556} |
| `x11vncPssKb` | {'int': 1556} |
| `xfcePanelPssKb` | {'int': 1556} |
| `xfwm4PssKb` | {'int': 1556} |
| `xvfbPssKb` | {'int': 1556} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 305} |
| `kind` | {'str': 305} |
| `source` | {'str': 305} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1556 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
