# sandbox_telemetry_parse — 2026-12-30 10:14:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2952407 lines=4189
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1906 |
| `process_role_sample` | 1906 |
| `store_fuse_start` | 369 |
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
| `chromeBrowserPssKb` | {'int': 1906} |
| `chromeGpuPssKb` | {'int': 1906} |
| `chromeOtherPssKb` | {'int': 1906} |
| `chromeProcesses` | {'int': 1906} |
| `chromeProfiles` | {'int': 1906} |
| `chromeRendererMaxPssKb` | {'int': 1906} |
| `chromeRendererPssKb` | {'int': 1906} |
| `chromeRenderers` | {'int': 1906} |
| `chromeTabs` | {'int': 1906} |
| `chromeTabsProbedProfiles` | {'int': 1906} |
| `chromeUtilityPssKb` | {'int': 1906} |
| `desktopPssKb` | {'int': 1906} |
| `hostPssKb` | {'int': 1906} |
| `initMode` | {'str': 1906} |
| `kind` | {'str': 1906} |
| `memAvailableKb` | {'int': 1906} |
| `memTotalKb` | {'int': 1906} |
| `memoryTuning` | {'bool': 1906} |
| `otherPssKb` | {'int': 1906} |
| `processes` | {'int': 1906} |
| `pssFallbackProcesses` | {'int': 1906} |
| `pssShmemKb` | {'int': 1906} |
| `shmemKb` | {'int': 1906} |
| `systemdProcesses` | {'int': 1906} |
| `systemdPssKb` | {'int': 1906} |
| `tmpfsDevShmKb` | {'int': 1906} |
| `tmpfsOtherKb` | {'int': 1906} |
| `tmpfsRunKb` | {'int': 1906} |
| `tmpfsRunUserKb` | {'int': 1906} |
| `tmpfsTailnetKb` | {'int': 1906} |
| `tmpfsTotalUsedKb` | {'int': 1906} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1906} |
| `boundedLogPssKb` | {'int': 1906} |
| `boxNodeOtherPssKb` | {'int': 1906} |
| `boxSystemPssKb` | {'int': 1906} |
| `cookiePersistPssKb` | {'int': 1906} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1906} |
| `desktopOtherPssKb` | {'int': 1906} |
| `egressTunnelPssKb` | {'int': 1906} |
| `execDaemonPrimaryPssKb` | {'int': 1906} |
| `execDaemonWindowProcesses` | {'int': 1906} |
| `execDaemonWindowPssKb` | {'int': 1906} |
| `exitWatchPssKb` | {'int': 1906} |
| `kind` | {'str': 1906} |
| `memoryTuning` | {'bool': 1906} |
| `memoryWatchPssKb` | {'int': 1906} |
| `picomPssKb` | {'int': 1906} |
| `playwrightServerPssKb` | {'int': 1906} |
| `playwrightWorkerPssKb` | {'int': 1906} |
| `sandHostPssKb` | {'int': 1906} |
| `sessionSyncPssKb` | {'int': 1906} |
| `storeFusePssKb` | {'int': 1906} |
| `supervisorPssKb` | {'int': 1906} |
| `systemdJournaldPssKb` | {'int': 1906} |
| `systemdOtherPssKb` | {'int': 1906} |
| `trustAnchorsPssKb` | {'int': 1906} |
| `uaGovernorPssKb` | {'int': 1906} |
| `unrecognizedNodeProcesses` | {'int': 1906} |
| `unrecognizedNodePssKb` | {'int': 1906} |
| `unrecognizedOtherPssKb` | {'int': 1906} |
| `webBotAuthPssKb` | {'int': 1906} |
| `websockifyPssKb` | {'int': 1906} |
| `windowRouterPssKb` | {'int': 1906} |
| `x11vncPssKb` | {'int': 1906} |
| `xfcePanelPssKb` | {'int': 1906} |
| `xfwm4PssKb` | {'int': 1906} |
| `xvfbPssKb` | {'int': 1906} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 369} |
| `kind` | {'str': 369} |
| `source` | {'str': 369} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1906 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
