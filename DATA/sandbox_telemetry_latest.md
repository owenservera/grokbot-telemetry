# sandbox_telemetry_parse — 2026-12-28 17:48:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=236099 lines=342
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 152 |
| `process_role_sample` | 152 |
| `store_fuse_start` | 30 |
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
| `chromeBrowserPssKb` | {'int': 152} |
| `chromeGpuPssKb` | {'int': 152} |
| `chromeOtherPssKb` | {'int': 152} |
| `chromeProcesses` | {'int': 152} |
| `chromeProfiles` | {'int': 152} |
| `chromeRendererMaxPssKb` | {'int': 152} |
| `chromeRendererPssKb` | {'int': 152} |
| `chromeRenderers` | {'int': 152} |
| `chromeTabs` | {'int': 152} |
| `chromeTabsProbedProfiles` | {'int': 152} |
| `chromeUtilityPssKb` | {'int': 152} |
| `desktopPssKb` | {'int': 152} |
| `hostPssKb` | {'int': 152} |
| `initMode` | {'str': 152} |
| `kind` | {'str': 152} |
| `memAvailableKb` | {'int': 152} |
| `memTotalKb` | {'int': 152} |
| `memoryTuning` | {'bool': 152} |
| `otherPssKb` | {'int': 152} |
| `processes` | {'int': 152} |
| `pssFallbackProcesses` | {'int': 152} |
| `pssShmemKb` | {'int': 152} |
| `shmemKb` | {'int': 152} |
| `systemdProcesses` | {'int': 152} |
| `systemdPssKb` | {'int': 152} |
| `tmpfsDevShmKb` | {'int': 152} |
| `tmpfsOtherKb` | {'int': 152} |
| `tmpfsRunKb` | {'int': 152} |
| `tmpfsRunUserKb` | {'int': 152} |
| `tmpfsTailnetKb` | {'int': 152} |
| `tmpfsTotalUsedKb` | {'int': 152} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 152} |
| `boundedLogPssKb` | {'int': 152} |
| `boxNodeOtherPssKb` | {'int': 152} |
| `boxSystemPssKb` | {'int': 152} |
| `cookiePersistPssKb` | {'int': 152} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 152} |
| `desktopOtherPssKb` | {'int': 152} |
| `egressTunnelPssKb` | {'int': 152} |
| `execDaemonPrimaryPssKb` | {'int': 152} |
| `execDaemonWindowProcesses` | {'int': 152} |
| `execDaemonWindowPssKb` | {'int': 152} |
| `exitWatchPssKb` | {'int': 152} |
| `kind` | {'str': 152} |
| `memoryTuning` | {'bool': 152} |
| `memoryWatchPssKb` | {'int': 152} |
| `picomPssKb` | {'int': 152} |
| `playwrightServerPssKb` | {'int': 152} |
| `playwrightWorkerPssKb` | {'int': 152} |
| `sandHostPssKb` | {'int': 152} |
| `sessionSyncPssKb` | {'int': 152} |
| `storeFusePssKb` | {'int': 152} |
| `supervisorPssKb` | {'int': 152} |
| `systemdJournaldPssKb` | {'int': 152} |
| `systemdOtherPssKb` | {'int': 152} |
| `trustAnchorsPssKb` | {'int': 152} |
| `uaGovernorPssKb` | {'int': 152} |
| `unrecognizedNodeProcesses` | {'int': 152} |
| `unrecognizedNodePssKb` | {'int': 152} |
| `unrecognizedOtherPssKb` | {'int': 152} |
| `webBotAuthPssKb` | {'int': 152} |
| `websockifyPssKb` | {'int': 152} |
| `windowRouterPssKb` | {'int': 152} |
| `x11vncPssKb` | {'int': 152} |
| `xfcePanelPssKb` | {'int': 152} |
| `xfwm4PssKb` | {'int': 152} |
| `xvfbPssKb` | {'int': 152} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 30} |
| `kind` | {'str': 30} |
| `source` | {'str': 30} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=152 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
