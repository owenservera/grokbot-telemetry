# sandbox_telemetry_parse — 2026-12-31 01:47:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3960441 lines=5632
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2556 |
| `process_role_sample` | 2556 |
| `store_fuse_start` | 508 |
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
| `chromeBrowserPssKb` | {'int': 2556} |
| `chromeGpuPssKb` | {'int': 2556} |
| `chromeOtherPssKb` | {'int': 2556} |
| `chromeProcesses` | {'int': 2556} |
| `chromeProfiles` | {'int': 2556} |
| `chromeRendererMaxPssKb` | {'int': 2556} |
| `chromeRendererPssKb` | {'int': 2556} |
| `chromeRenderers` | {'int': 2556} |
| `chromeTabs` | {'int': 2556} |
| `chromeTabsProbedProfiles` | {'int': 2556} |
| `chromeUtilityPssKb` | {'int': 2556} |
| `desktopPssKb` | {'int': 2556} |
| `hostPssKb` | {'int': 2556} |
| `initMode` | {'str': 2556} |
| `kind` | {'str': 2556} |
| `memAvailableKb` | {'int': 2556} |
| `memTotalKb` | {'int': 2556} |
| `memoryTuning` | {'bool': 2556} |
| `otherPssKb` | {'int': 2556} |
| `processes` | {'int': 2556} |
| `pssFallbackProcesses` | {'int': 2556} |
| `pssShmemKb` | {'int': 2556} |
| `shmemKb` | {'int': 2556} |
| `systemdProcesses` | {'int': 2556} |
| `systemdPssKb` | {'int': 2556} |
| `tmpfsDevShmKb` | {'int': 2556} |
| `tmpfsOtherKb` | {'int': 2556} |
| `tmpfsRunKb` | {'int': 2556} |
| `tmpfsRunUserKb` | {'int': 2556} |
| `tmpfsTailnetKb` | {'int': 2556} |
| `tmpfsTotalUsedKb` | {'int': 2556} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2556} |
| `boundedLogPssKb` | {'int': 2556} |
| `boxNodeOtherPssKb` | {'int': 2556} |
| `boxSystemPssKb` | {'int': 2556} |
| `cookiePersistPssKb` | {'int': 2556} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2556} |
| `desktopOtherPssKb` | {'int': 2556} |
| `egressTunnelPssKb` | {'int': 2556} |
| `execDaemonPrimaryPssKb` | {'int': 2556} |
| `execDaemonWindowProcesses` | {'int': 2556} |
| `execDaemonWindowPssKb` | {'int': 2556} |
| `exitWatchPssKb` | {'int': 2556} |
| `kind` | {'str': 2556} |
| `memoryTuning` | {'bool': 2556} |
| `memoryWatchPssKb` | {'int': 2556} |
| `picomPssKb` | {'int': 2556} |
| `playwrightServerPssKb` | {'int': 2556} |
| `playwrightWorkerPssKb` | {'int': 2556} |
| `sandHostPssKb` | {'int': 2556} |
| `sessionSyncPssKb` | {'int': 2556} |
| `storeFusePssKb` | {'int': 2556} |
| `supervisorPssKb` | {'int': 2556} |
| `systemdJournaldPssKb` | {'int': 2556} |
| `systemdOtherPssKb` | {'int': 2556} |
| `trustAnchorsPssKb` | {'int': 2556} |
| `uaGovernorPssKb` | {'int': 2556} |
| `unrecognizedNodeProcesses` | {'int': 2556} |
| `unrecognizedNodePssKb` | {'int': 2556} |
| `unrecognizedOtherPssKb` | {'int': 2556} |
| `webBotAuthPssKb` | {'int': 2556} |
| `websockifyPssKb` | {'int': 2556} |
| `windowRouterPssKb` | {'int': 2556} |
| `x11vncPssKb` | {'int': 2556} |
| `xfcePanelPssKb` | {'int': 2556} |
| `xfwm4PssKb` | {'int': 2556} |
| `xvfbPssKb` | {'int': 2556} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 508} |
| `kind` | {'str': 508} |
| `source` | {'str': 508} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2556 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
