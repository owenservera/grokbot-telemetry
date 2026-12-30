# sandbox_telemetry_parse — 2026-12-30 15:22:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3278057 lines=4654
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2116 |
| `process_role_sample` | 2116 |
| `store_fuse_start` | 414 |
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
| `chromeBrowserPssKb` | {'int': 2116} |
| `chromeGpuPssKb` | {'int': 2116} |
| `chromeOtherPssKb` | {'int': 2116} |
| `chromeProcesses` | {'int': 2116} |
| `chromeProfiles` | {'int': 2116} |
| `chromeRendererMaxPssKb` | {'int': 2116} |
| `chromeRendererPssKb` | {'int': 2116} |
| `chromeRenderers` | {'int': 2116} |
| `chromeTabs` | {'int': 2116} |
| `chromeTabsProbedProfiles` | {'int': 2116} |
| `chromeUtilityPssKb` | {'int': 2116} |
| `desktopPssKb` | {'int': 2116} |
| `hostPssKb` | {'int': 2116} |
| `initMode` | {'str': 2116} |
| `kind` | {'str': 2116} |
| `memAvailableKb` | {'int': 2116} |
| `memTotalKb` | {'int': 2116} |
| `memoryTuning` | {'bool': 2116} |
| `otherPssKb` | {'int': 2116} |
| `processes` | {'int': 2116} |
| `pssFallbackProcesses` | {'int': 2116} |
| `pssShmemKb` | {'int': 2116} |
| `shmemKb` | {'int': 2116} |
| `systemdProcesses` | {'int': 2116} |
| `systemdPssKb` | {'int': 2116} |
| `tmpfsDevShmKb` | {'int': 2116} |
| `tmpfsOtherKb` | {'int': 2116} |
| `tmpfsRunKb` | {'int': 2116} |
| `tmpfsRunUserKb` | {'int': 2116} |
| `tmpfsTailnetKb` | {'int': 2116} |
| `tmpfsTotalUsedKb` | {'int': 2116} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2116} |
| `boundedLogPssKb` | {'int': 2116} |
| `boxNodeOtherPssKb` | {'int': 2116} |
| `boxSystemPssKb` | {'int': 2116} |
| `cookiePersistPssKb` | {'int': 2116} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2116} |
| `desktopOtherPssKb` | {'int': 2116} |
| `egressTunnelPssKb` | {'int': 2116} |
| `execDaemonPrimaryPssKb` | {'int': 2116} |
| `execDaemonWindowProcesses` | {'int': 2116} |
| `execDaemonWindowPssKb` | {'int': 2116} |
| `exitWatchPssKb` | {'int': 2116} |
| `kind` | {'str': 2116} |
| `memoryTuning` | {'bool': 2116} |
| `memoryWatchPssKb` | {'int': 2116} |
| `picomPssKb` | {'int': 2116} |
| `playwrightServerPssKb` | {'int': 2116} |
| `playwrightWorkerPssKb` | {'int': 2116} |
| `sandHostPssKb` | {'int': 2116} |
| `sessionSyncPssKb` | {'int': 2116} |
| `storeFusePssKb` | {'int': 2116} |
| `supervisorPssKb` | {'int': 2116} |
| `systemdJournaldPssKb` | {'int': 2116} |
| `systemdOtherPssKb` | {'int': 2116} |
| `trustAnchorsPssKb` | {'int': 2116} |
| `uaGovernorPssKb` | {'int': 2116} |
| `unrecognizedNodeProcesses` | {'int': 2116} |
| `unrecognizedNodePssKb` | {'int': 2116} |
| `unrecognizedOtherPssKb` | {'int': 2116} |
| `webBotAuthPssKb` | {'int': 2116} |
| `websockifyPssKb` | {'int': 2116} |
| `windowRouterPssKb` | {'int': 2116} |
| `x11vncPssKb` | {'int': 2116} |
| `xfcePanelPssKb` | {'int': 2116} |
| `xfwm4PssKb` | {'int': 2116} |
| `xvfbPssKb` | {'int': 2116} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 414} |
| `kind` | {'str': 414} |
| `source` | {'str': 414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2116 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
