# sandbox_telemetry_parse — 2026-12-30 20:37:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3619147 lines=5142
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2336 |
| `process_role_sample` | 2336 |
| `store_fuse_start` | 460 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2336} |
| `chromeGpuPssKb` | {'int': 2336} |
| `chromeOtherPssKb` | {'int': 2336} |
| `chromeProcesses` | {'int': 2336} |
| `chromeProfiles` | {'int': 2336} |
| `chromeRendererMaxPssKb` | {'int': 2336} |
| `chromeRendererPssKb` | {'int': 2336} |
| `chromeRenderers` | {'int': 2336} |
| `chromeTabs` | {'int': 2336} |
| `chromeTabsProbedProfiles` | {'int': 2336} |
| `chromeUtilityPssKb` | {'int': 2336} |
| `desktopPssKb` | {'int': 2336} |
| `hostPssKb` | {'int': 2336} |
| `initMode` | {'str': 2336} |
| `kind` | {'str': 2336} |
| `memAvailableKb` | {'int': 2336} |
| `memTotalKb` | {'int': 2336} |
| `memoryTuning` | {'bool': 2336} |
| `otherPssKb` | {'int': 2336} |
| `processes` | {'int': 2336} |
| `pssFallbackProcesses` | {'int': 2336} |
| `pssShmemKb` | {'int': 2336} |
| `shmemKb` | {'int': 2336} |
| `systemdProcesses` | {'int': 2336} |
| `systemdPssKb` | {'int': 2336} |
| `tmpfsDevShmKb` | {'int': 2336} |
| `tmpfsOtherKb` | {'int': 2336} |
| `tmpfsRunKb` | {'int': 2336} |
| `tmpfsRunUserKb` | {'int': 2336} |
| `tmpfsTailnetKb` | {'int': 2336} |
| `tmpfsTotalUsedKb` | {'int': 2336} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2336} |
| `boundedLogPssKb` | {'int': 2336} |
| `boxNodeOtherPssKb` | {'int': 2336} |
| `boxSystemPssKb` | {'int': 2336} |
| `cookiePersistPssKb` | {'int': 2336} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2336} |
| `desktopOtherPssKb` | {'int': 2336} |
| `egressTunnelPssKb` | {'int': 2336} |
| `execDaemonPrimaryPssKb` | {'int': 2336} |
| `execDaemonWindowProcesses` | {'int': 2336} |
| `execDaemonWindowPssKb` | {'int': 2336} |
| `exitWatchPssKb` | {'int': 2336} |
| `kind` | {'str': 2336} |
| `memoryTuning` | {'bool': 2336} |
| `memoryWatchPssKb` | {'int': 2336} |
| `picomPssKb` | {'int': 2336} |
| `playwrightServerPssKb` | {'int': 2336} |
| `playwrightWorkerPssKb` | {'int': 2336} |
| `sandHostPssKb` | {'int': 2336} |
| `sessionSyncPssKb` | {'int': 2336} |
| `storeFusePssKb` | {'int': 2336} |
| `supervisorPssKb` | {'int': 2336} |
| `systemdJournaldPssKb` | {'int': 2336} |
| `systemdOtherPssKb` | {'int': 2336} |
| `trustAnchorsPssKb` | {'int': 2336} |
| `uaGovernorPssKb` | {'int': 2336} |
| `unrecognizedNodeProcesses` | {'int': 2336} |
| `unrecognizedNodePssKb` | {'int': 2336} |
| `unrecognizedOtherPssKb` | {'int': 2336} |
| `webBotAuthPssKb` | {'int': 2336} |
| `websockifyPssKb` | {'int': 2336} |
| `windowRouterPssKb` | {'int': 2336} |
| `x11vncPssKb` | {'int': 2336} |
| `xfcePanelPssKb` | {'int': 2336} |
| `xfwm4PssKb` | {'int': 2336} |
| `xvfbPssKb` | {'int': 2336} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 460} |
| `kind` | {'str': 460} |
| `source` | {'str': 460} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2336 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
