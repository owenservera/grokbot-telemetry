# sandbox_telemetry_parse — 2026-12-29 18:58:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1921301 lines=2733
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1240 |
| `process_role_sample` | 1240 |
| `store_fuse_start` | 245 |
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
| `chromeBrowserPssKb` | {'int': 1240} |
| `chromeGpuPssKb` | {'int': 1240} |
| `chromeOtherPssKb` | {'int': 1240} |
| `chromeProcesses` | {'int': 1240} |
| `chromeProfiles` | {'int': 1240} |
| `chromeRendererMaxPssKb` | {'int': 1240} |
| `chromeRendererPssKb` | {'int': 1240} |
| `chromeRenderers` | {'int': 1240} |
| `chromeTabs` | {'int': 1240} |
| `chromeTabsProbedProfiles` | {'int': 1240} |
| `chromeUtilityPssKb` | {'int': 1240} |
| `desktopPssKb` | {'int': 1240} |
| `hostPssKb` | {'int': 1240} |
| `initMode` | {'str': 1240} |
| `kind` | {'str': 1240} |
| `memAvailableKb` | {'int': 1240} |
| `memTotalKb` | {'int': 1240} |
| `memoryTuning` | {'bool': 1240} |
| `otherPssKb` | {'int': 1240} |
| `processes` | {'int': 1240} |
| `pssFallbackProcesses` | {'int': 1240} |
| `pssShmemKb` | {'int': 1240} |
| `shmemKb` | {'int': 1240} |
| `systemdProcesses` | {'int': 1240} |
| `systemdPssKb` | {'int': 1240} |
| `tmpfsDevShmKb` | {'int': 1240} |
| `tmpfsOtherKb` | {'int': 1240} |
| `tmpfsRunKb` | {'int': 1240} |
| `tmpfsRunUserKb` | {'int': 1240} |
| `tmpfsTailnetKb` | {'int': 1240} |
| `tmpfsTotalUsedKb` | {'int': 1240} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1240} |
| `boundedLogPssKb` | {'int': 1240} |
| `boxNodeOtherPssKb` | {'int': 1240} |
| `boxSystemPssKb` | {'int': 1240} |
| `cookiePersistPssKb` | {'int': 1240} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1240} |
| `desktopOtherPssKb` | {'int': 1240} |
| `egressTunnelPssKb` | {'int': 1240} |
| `execDaemonPrimaryPssKb` | {'int': 1240} |
| `execDaemonWindowProcesses` | {'int': 1240} |
| `execDaemonWindowPssKb` | {'int': 1240} |
| `exitWatchPssKb` | {'int': 1240} |
| `kind` | {'str': 1240} |
| `memoryTuning` | {'bool': 1240} |
| `memoryWatchPssKb` | {'int': 1240} |
| `picomPssKb` | {'int': 1240} |
| `playwrightServerPssKb` | {'int': 1240} |
| `playwrightWorkerPssKb` | {'int': 1240} |
| `sandHostPssKb` | {'int': 1240} |
| `sessionSyncPssKb` | {'int': 1240} |
| `storeFusePssKb` | {'int': 1240} |
| `supervisorPssKb` | {'int': 1240} |
| `systemdJournaldPssKb` | {'int': 1240} |
| `systemdOtherPssKb` | {'int': 1240} |
| `trustAnchorsPssKb` | {'int': 1240} |
| `uaGovernorPssKb` | {'int': 1240} |
| `unrecognizedNodeProcesses` | {'int': 1240} |
| `unrecognizedNodePssKb` | {'int': 1240} |
| `unrecognizedOtherPssKb` | {'int': 1240} |
| `webBotAuthPssKb` | {'int': 1240} |
| `websockifyPssKb` | {'int': 1240} |
| `windowRouterPssKb` | {'int': 1240} |
| `x11vncPssKb` | {'int': 1240} |
| `xfcePanelPssKb` | {'int': 1240} |
| `xfwm4PssKb` | {'int': 1240} |
| `xvfbPssKb` | {'int': 1240} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 245} |
| `kind` | {'str': 245} |
| `source` | {'str': 245} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1240 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
