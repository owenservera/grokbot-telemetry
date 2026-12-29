# sandbox_telemetry_parse — 2026-12-29 18:05:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1861014 lines=2649
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1201 |
| `process_role_sample` | 1201 |
| `store_fuse_start` | 239 |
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
| `chromeBrowserPssKb` | {'int': 1201} |
| `chromeGpuPssKb` | {'int': 1201} |
| `chromeOtherPssKb` | {'int': 1201} |
| `chromeProcesses` | {'int': 1201} |
| `chromeProfiles` | {'int': 1201} |
| `chromeRendererMaxPssKb` | {'int': 1201} |
| `chromeRendererPssKb` | {'int': 1201} |
| `chromeRenderers` | {'int': 1201} |
| `chromeTabs` | {'int': 1201} |
| `chromeTabsProbedProfiles` | {'int': 1201} |
| `chromeUtilityPssKb` | {'int': 1201} |
| `desktopPssKb` | {'int': 1201} |
| `hostPssKb` | {'int': 1201} |
| `initMode` | {'str': 1201} |
| `kind` | {'str': 1201} |
| `memAvailableKb` | {'int': 1201} |
| `memTotalKb` | {'int': 1201} |
| `memoryTuning` | {'bool': 1201} |
| `otherPssKb` | {'int': 1201} |
| `processes` | {'int': 1201} |
| `pssFallbackProcesses` | {'int': 1201} |
| `pssShmemKb` | {'int': 1201} |
| `shmemKb` | {'int': 1201} |
| `systemdProcesses` | {'int': 1201} |
| `systemdPssKb` | {'int': 1201} |
| `tmpfsDevShmKb` | {'int': 1201} |
| `tmpfsOtherKb` | {'int': 1201} |
| `tmpfsRunKb` | {'int': 1201} |
| `tmpfsRunUserKb` | {'int': 1201} |
| `tmpfsTailnetKb` | {'int': 1201} |
| `tmpfsTotalUsedKb` | {'int': 1201} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1201} |
| `boundedLogPssKb` | {'int': 1201} |
| `boxNodeOtherPssKb` | {'int': 1201} |
| `boxSystemPssKb` | {'int': 1201} |
| `cookiePersistPssKb` | {'int': 1201} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1201} |
| `desktopOtherPssKb` | {'int': 1201} |
| `egressTunnelPssKb` | {'int': 1201} |
| `execDaemonPrimaryPssKb` | {'int': 1201} |
| `execDaemonWindowProcesses` | {'int': 1201} |
| `execDaemonWindowPssKb` | {'int': 1201} |
| `exitWatchPssKb` | {'int': 1201} |
| `kind` | {'str': 1201} |
| `memoryTuning` | {'bool': 1201} |
| `memoryWatchPssKb` | {'int': 1201} |
| `picomPssKb` | {'int': 1201} |
| `playwrightServerPssKb` | {'int': 1201} |
| `playwrightWorkerPssKb` | {'int': 1201} |
| `sandHostPssKb` | {'int': 1201} |
| `sessionSyncPssKb` | {'int': 1201} |
| `storeFusePssKb` | {'int': 1201} |
| `supervisorPssKb` | {'int': 1201} |
| `systemdJournaldPssKb` | {'int': 1201} |
| `systemdOtherPssKb` | {'int': 1201} |
| `trustAnchorsPssKb` | {'int': 1201} |
| `uaGovernorPssKb` | {'int': 1201} |
| `unrecognizedNodeProcesses` | {'int': 1201} |
| `unrecognizedNodePssKb` | {'int': 1201} |
| `unrecognizedOtherPssKb` | {'int': 1201} |
| `webBotAuthPssKb` | {'int': 1201} |
| `websockifyPssKb` | {'int': 1201} |
| `windowRouterPssKb` | {'int': 1201} |
| `x11vncPssKb` | {'int': 1201} |
| `xfcePanelPssKb` | {'int': 1201} |
| `xfwm4PssKb` | {'int': 1201} |
| `xvfbPssKb` | {'int': 1201} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 239} |
| `kind` | {'str': 239} |
| `source` | {'str': 239} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1201 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
