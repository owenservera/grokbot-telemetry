# sandbox_telemetry_parse — 2026-12-29 11:27:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1422994 lines=2029
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 918 |
| `process_role_sample` | 918 |
| `store_fuse_start` | 185 |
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
| `chromeBrowserPssKb` | {'int': 918} |
| `chromeGpuPssKb` | {'int': 918} |
| `chromeOtherPssKb` | {'int': 918} |
| `chromeProcesses` | {'int': 918} |
| `chromeProfiles` | {'int': 918} |
| `chromeRendererMaxPssKb` | {'int': 918} |
| `chromeRendererPssKb` | {'int': 918} |
| `chromeRenderers` | {'int': 918} |
| `chromeTabs` | {'int': 918} |
| `chromeTabsProbedProfiles` | {'int': 918} |
| `chromeUtilityPssKb` | {'int': 918} |
| `desktopPssKb` | {'int': 918} |
| `hostPssKb` | {'int': 918} |
| `initMode` | {'str': 918} |
| `kind` | {'str': 918} |
| `memAvailableKb` | {'int': 918} |
| `memTotalKb` | {'int': 918} |
| `memoryTuning` | {'bool': 918} |
| `otherPssKb` | {'int': 918} |
| `processes` | {'int': 918} |
| `pssFallbackProcesses` | {'int': 918} |
| `pssShmemKb` | {'int': 918} |
| `shmemKb` | {'int': 918} |
| `systemdProcesses` | {'int': 918} |
| `systemdPssKb` | {'int': 918} |
| `tmpfsDevShmKb` | {'int': 918} |
| `tmpfsOtherKb` | {'int': 918} |
| `tmpfsRunKb` | {'int': 918} |
| `tmpfsRunUserKb` | {'int': 918} |
| `tmpfsTailnetKb` | {'int': 918} |
| `tmpfsTotalUsedKb` | {'int': 918} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 918} |
| `boundedLogPssKb` | {'int': 918} |
| `boxNodeOtherPssKb` | {'int': 918} |
| `boxSystemPssKb` | {'int': 918} |
| `cookiePersistPssKb` | {'int': 918} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 918} |
| `desktopOtherPssKb` | {'int': 918} |
| `egressTunnelPssKb` | {'int': 918} |
| `execDaemonPrimaryPssKb` | {'int': 918} |
| `execDaemonWindowProcesses` | {'int': 918} |
| `execDaemonWindowPssKb` | {'int': 918} |
| `exitWatchPssKb` | {'int': 918} |
| `kind` | {'str': 918} |
| `memoryTuning` | {'bool': 918} |
| `memoryWatchPssKb` | {'int': 918} |
| `picomPssKb` | {'int': 918} |
| `playwrightServerPssKb` | {'int': 918} |
| `playwrightWorkerPssKb` | {'int': 918} |
| `sandHostPssKb` | {'int': 918} |
| `sessionSyncPssKb` | {'int': 918} |
| `storeFusePssKb` | {'int': 918} |
| `supervisorPssKb` | {'int': 918} |
| `systemdJournaldPssKb` | {'int': 918} |
| `systemdOtherPssKb` | {'int': 918} |
| `trustAnchorsPssKb` | {'int': 918} |
| `uaGovernorPssKb` | {'int': 918} |
| `unrecognizedNodeProcesses` | {'int': 918} |
| `unrecognizedNodePssKb` | {'int': 918} |
| `unrecognizedOtherPssKb` | {'int': 918} |
| `webBotAuthPssKb` | {'int': 918} |
| `websockifyPssKb` | {'int': 918} |
| `windowRouterPssKb` | {'int': 918} |
| `x11vncPssKb` | {'int': 918} |
| `xfcePanelPssKb` | {'int': 918} |
| `xfwm4PssKb` | {'int': 918} |
| `xvfbPssKb` | {'int': 918} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 185} |
| `kind` | {'str': 185} |
| `source` | {'str': 185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=918 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
