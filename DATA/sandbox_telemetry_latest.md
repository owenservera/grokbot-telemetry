# sandbox_telemetry_parse — 2026-12-28 16:43:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=161688 lines=235
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 104 |
| `process_role_sample` | 104 |
| `store_fuse_start` | 19 |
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
| `chromeBrowserPssKb` | {'int': 104} |
| `chromeGpuPssKb` | {'int': 104} |
| `chromeOtherPssKb` | {'int': 104} |
| `chromeProcesses` | {'int': 104} |
| `chromeProfiles` | {'int': 104} |
| `chromeRendererMaxPssKb` | {'int': 104} |
| `chromeRendererPssKb` | {'int': 104} |
| `chromeRenderers` | {'int': 104} |
| `chromeTabs` | {'int': 104} |
| `chromeTabsProbedProfiles` | {'int': 104} |
| `chromeUtilityPssKb` | {'int': 104} |
| `desktopPssKb` | {'int': 104} |
| `hostPssKb` | {'int': 104} |
| `initMode` | {'str': 104} |
| `kind` | {'str': 104} |
| `memAvailableKb` | {'int': 104} |
| `memTotalKb` | {'int': 104} |
| `memoryTuning` | {'bool': 104} |
| `otherPssKb` | {'int': 104} |
| `processes` | {'int': 104} |
| `pssFallbackProcesses` | {'int': 104} |
| `pssShmemKb` | {'int': 104} |
| `shmemKb` | {'int': 104} |
| `systemdProcesses` | {'int': 104} |
| `systemdPssKb` | {'int': 104} |
| `tmpfsDevShmKb` | {'int': 104} |
| `tmpfsOtherKb` | {'int': 104} |
| `tmpfsRunKb` | {'int': 104} |
| `tmpfsRunUserKb` | {'int': 104} |
| `tmpfsTailnetKb` | {'int': 104} |
| `tmpfsTotalUsedKb` | {'int': 104} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 104} |
| `boundedLogPssKb` | {'int': 104} |
| `boxNodeOtherPssKb` | {'int': 104} |
| `boxSystemPssKb` | {'int': 104} |
| `cookiePersistPssKb` | {'int': 104} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 104} |
| `desktopOtherPssKb` | {'int': 104} |
| `egressTunnelPssKb` | {'int': 104} |
| `execDaemonPrimaryPssKb` | {'int': 104} |
| `execDaemonWindowProcesses` | {'int': 104} |
| `execDaemonWindowPssKb` | {'int': 104} |
| `exitWatchPssKb` | {'int': 104} |
| `kind` | {'str': 104} |
| `memoryTuning` | {'bool': 104} |
| `memoryWatchPssKb` | {'int': 104} |
| `picomPssKb` | {'int': 104} |
| `playwrightServerPssKb` | {'int': 104} |
| `playwrightWorkerPssKb` | {'int': 104} |
| `sandHostPssKb` | {'int': 104} |
| `sessionSyncPssKb` | {'int': 104} |
| `storeFusePssKb` | {'int': 104} |
| `supervisorPssKb` | {'int': 104} |
| `systemdJournaldPssKb` | {'int': 104} |
| `systemdOtherPssKb` | {'int': 104} |
| `trustAnchorsPssKb` | {'int': 104} |
| `uaGovernorPssKb` | {'int': 104} |
| `unrecognizedNodeProcesses` | {'int': 104} |
| `unrecognizedNodePssKb` | {'int': 104} |
| `unrecognizedOtherPssKb` | {'int': 104} |
| `webBotAuthPssKb` | {'int': 104} |
| `websockifyPssKb` | {'int': 104} |
| `windowRouterPssKb` | {'int': 104} |
| `x11vncPssKb` | {'int': 104} |
| `xfcePanelPssKb` | {'int': 104} |
| `xfwm4PssKb` | {'int': 104} |
| `xvfbPssKb` | {'int': 104} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 19} |
| `kind` | {'str': 19} |
| `source` | {'str': 19} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=104 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
