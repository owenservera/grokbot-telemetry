# sandbox_telemetry_parse — 2026-12-28 16:33:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=153859 lines=223
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 99 |
| `process_role_sample` | 99 |
| `store_fuse_start` | 17 |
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
| `chromeBrowserPssKb` | {'int': 99} |
| `chromeGpuPssKb` | {'int': 99} |
| `chromeOtherPssKb` | {'int': 99} |
| `chromeProcesses` | {'int': 99} |
| `chromeProfiles` | {'int': 99} |
| `chromeRendererMaxPssKb` | {'int': 99} |
| `chromeRendererPssKb` | {'int': 99} |
| `chromeRenderers` | {'int': 99} |
| `chromeTabs` | {'int': 99} |
| `chromeTabsProbedProfiles` | {'int': 99} |
| `chromeUtilityPssKb` | {'int': 99} |
| `desktopPssKb` | {'int': 99} |
| `hostPssKb` | {'int': 99} |
| `initMode` | {'str': 99} |
| `kind` | {'str': 99} |
| `memAvailableKb` | {'int': 99} |
| `memTotalKb` | {'int': 99} |
| `memoryTuning` | {'bool': 99} |
| `otherPssKb` | {'int': 99} |
| `processes` | {'int': 99} |
| `pssFallbackProcesses` | {'int': 99} |
| `pssShmemKb` | {'int': 99} |
| `shmemKb` | {'int': 99} |
| `systemdProcesses` | {'int': 99} |
| `systemdPssKb` | {'int': 99} |
| `tmpfsDevShmKb` | {'int': 99} |
| `tmpfsOtherKb` | {'int': 99} |
| `tmpfsRunKb` | {'int': 99} |
| `tmpfsRunUserKb` | {'int': 99} |
| `tmpfsTailnetKb` | {'int': 99} |
| `tmpfsTotalUsedKb` | {'int': 99} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 99} |
| `boundedLogPssKb` | {'int': 99} |
| `boxNodeOtherPssKb` | {'int': 99} |
| `boxSystemPssKb` | {'int': 99} |
| `cookiePersistPssKb` | {'int': 99} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 99} |
| `desktopOtherPssKb` | {'int': 99} |
| `egressTunnelPssKb` | {'int': 99} |
| `execDaemonPrimaryPssKb` | {'int': 99} |
| `execDaemonWindowProcesses` | {'int': 99} |
| `execDaemonWindowPssKb` | {'int': 99} |
| `exitWatchPssKb` | {'int': 99} |
| `kind` | {'str': 99} |
| `memoryTuning` | {'bool': 99} |
| `memoryWatchPssKb` | {'int': 99} |
| `picomPssKb` | {'int': 99} |
| `playwrightServerPssKb` | {'int': 99} |
| `playwrightWorkerPssKb` | {'int': 99} |
| `sandHostPssKb` | {'int': 99} |
| `sessionSyncPssKb` | {'int': 99} |
| `storeFusePssKb` | {'int': 99} |
| `supervisorPssKb` | {'int': 99} |
| `systemdJournaldPssKb` | {'int': 99} |
| `systemdOtherPssKb` | {'int': 99} |
| `trustAnchorsPssKb` | {'int': 99} |
| `uaGovernorPssKb` | {'int': 99} |
| `unrecognizedNodeProcesses` | {'int': 99} |
| `unrecognizedNodePssKb` | {'int': 99} |
| `unrecognizedOtherPssKb` | {'int': 99} |
| `webBotAuthPssKb` | {'int': 99} |
| `websockifyPssKb` | {'int': 99} |
| `windowRouterPssKb` | {'int': 99} |
| `x11vncPssKb` | {'int': 99} |
| `xfcePanelPssKb` | {'int': 99} |
| `xfwm4PssKb` | {'int': 99} |
| `xvfbPssKb` | {'int': 99} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 17} |
| `kind` | {'str': 17} |
| `source` | {'str': 17} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=99 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
