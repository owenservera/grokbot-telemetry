# sandbox_telemetry_parse — 2026-12-30 16:20:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3341697 lines=4746
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2157 |
| `process_role_sample` | 2157 |
| `store_fuse_start` | 424 |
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
| `chromeBrowserPssKb` | {'int': 2157} |
| `chromeGpuPssKb` | {'int': 2157} |
| `chromeOtherPssKb` | {'int': 2157} |
| `chromeProcesses` | {'int': 2157} |
| `chromeProfiles` | {'int': 2157} |
| `chromeRendererMaxPssKb` | {'int': 2157} |
| `chromeRendererPssKb` | {'int': 2157} |
| `chromeRenderers` | {'int': 2157} |
| `chromeTabs` | {'int': 2157} |
| `chromeTabsProbedProfiles` | {'int': 2157} |
| `chromeUtilityPssKb` | {'int': 2157} |
| `desktopPssKb` | {'int': 2157} |
| `hostPssKb` | {'int': 2157} |
| `initMode` | {'str': 2157} |
| `kind` | {'str': 2157} |
| `memAvailableKb` | {'int': 2157} |
| `memTotalKb` | {'int': 2157} |
| `memoryTuning` | {'bool': 2157} |
| `otherPssKb` | {'int': 2157} |
| `processes` | {'int': 2157} |
| `pssFallbackProcesses` | {'int': 2157} |
| `pssShmemKb` | {'int': 2157} |
| `shmemKb` | {'int': 2157} |
| `systemdProcesses` | {'int': 2157} |
| `systemdPssKb` | {'int': 2157} |
| `tmpfsDevShmKb` | {'int': 2157} |
| `tmpfsOtherKb` | {'int': 2157} |
| `tmpfsRunKb` | {'int': 2157} |
| `tmpfsRunUserKb` | {'int': 2157} |
| `tmpfsTailnetKb` | {'int': 2157} |
| `tmpfsTotalUsedKb` | {'int': 2157} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2157} |
| `boundedLogPssKb` | {'int': 2157} |
| `boxNodeOtherPssKb` | {'int': 2157} |
| `boxSystemPssKb` | {'int': 2157} |
| `cookiePersistPssKb` | {'int': 2157} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2157} |
| `desktopOtherPssKb` | {'int': 2157} |
| `egressTunnelPssKb` | {'int': 2157} |
| `execDaemonPrimaryPssKb` | {'int': 2157} |
| `execDaemonWindowProcesses` | {'int': 2157} |
| `execDaemonWindowPssKb` | {'int': 2157} |
| `exitWatchPssKb` | {'int': 2157} |
| `kind` | {'str': 2157} |
| `memoryTuning` | {'bool': 2157} |
| `memoryWatchPssKb` | {'int': 2157} |
| `picomPssKb` | {'int': 2157} |
| `playwrightServerPssKb` | {'int': 2157} |
| `playwrightWorkerPssKb` | {'int': 2157} |
| `sandHostPssKb` | {'int': 2157} |
| `sessionSyncPssKb` | {'int': 2157} |
| `storeFusePssKb` | {'int': 2157} |
| `supervisorPssKb` | {'int': 2157} |
| `systemdJournaldPssKb` | {'int': 2157} |
| `systemdOtherPssKb` | {'int': 2157} |
| `trustAnchorsPssKb` | {'int': 2157} |
| `uaGovernorPssKb` | {'int': 2157} |
| `unrecognizedNodeProcesses` | {'int': 2157} |
| `unrecognizedNodePssKb` | {'int': 2157} |
| `unrecognizedOtherPssKb` | {'int': 2157} |
| `webBotAuthPssKb` | {'int': 2157} |
| `websockifyPssKb` | {'int': 2157} |
| `windowRouterPssKb` | {'int': 2157} |
| `x11vncPssKb` | {'int': 2157} |
| `xfcePanelPssKb` | {'int': 2157} |
| `xfwm4PssKb` | {'int': 2157} |
| `xvfbPssKb` | {'int': 2157} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 424} |
| `kind` | {'str': 424} |
| `source` | {'str': 424} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2157 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
