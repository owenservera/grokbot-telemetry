# sandbox_telemetry_parse — 2026-12-30 01:54:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2382744 lines=3385
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1538 |
| `process_role_sample` | 1538 |
| `store_fuse_start` | 301 |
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
| `chromeBrowserPssKb` | {'int': 1538} |
| `chromeGpuPssKb` | {'int': 1538} |
| `chromeOtherPssKb` | {'int': 1538} |
| `chromeProcesses` | {'int': 1538} |
| `chromeProfiles` | {'int': 1538} |
| `chromeRendererMaxPssKb` | {'int': 1538} |
| `chromeRendererPssKb` | {'int': 1538} |
| `chromeRenderers` | {'int': 1538} |
| `chromeTabs` | {'int': 1538} |
| `chromeTabsProbedProfiles` | {'int': 1538} |
| `chromeUtilityPssKb` | {'int': 1538} |
| `desktopPssKb` | {'int': 1538} |
| `hostPssKb` | {'int': 1538} |
| `initMode` | {'str': 1538} |
| `kind` | {'str': 1538} |
| `memAvailableKb` | {'int': 1538} |
| `memTotalKb` | {'int': 1538} |
| `memoryTuning` | {'bool': 1538} |
| `otherPssKb` | {'int': 1538} |
| `processes` | {'int': 1538} |
| `pssFallbackProcesses` | {'int': 1538} |
| `pssShmemKb` | {'int': 1538} |
| `shmemKb` | {'int': 1538} |
| `systemdProcesses` | {'int': 1538} |
| `systemdPssKb` | {'int': 1538} |
| `tmpfsDevShmKb` | {'int': 1538} |
| `tmpfsOtherKb` | {'int': 1538} |
| `tmpfsRunKb` | {'int': 1538} |
| `tmpfsRunUserKb` | {'int': 1538} |
| `tmpfsTailnetKb` | {'int': 1538} |
| `tmpfsTotalUsedKb` | {'int': 1538} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1538} |
| `boundedLogPssKb` | {'int': 1538} |
| `boxNodeOtherPssKb` | {'int': 1538} |
| `boxSystemPssKb` | {'int': 1538} |
| `cookiePersistPssKb` | {'int': 1538} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1538} |
| `desktopOtherPssKb` | {'int': 1538} |
| `egressTunnelPssKb` | {'int': 1538} |
| `execDaemonPrimaryPssKb` | {'int': 1538} |
| `execDaemonWindowProcesses` | {'int': 1538} |
| `execDaemonWindowPssKb` | {'int': 1538} |
| `exitWatchPssKb` | {'int': 1538} |
| `kind` | {'str': 1538} |
| `memoryTuning` | {'bool': 1538} |
| `memoryWatchPssKb` | {'int': 1538} |
| `picomPssKb` | {'int': 1538} |
| `playwrightServerPssKb` | {'int': 1538} |
| `playwrightWorkerPssKb` | {'int': 1538} |
| `sandHostPssKb` | {'int': 1538} |
| `sessionSyncPssKb` | {'int': 1538} |
| `storeFusePssKb` | {'int': 1538} |
| `supervisorPssKb` | {'int': 1538} |
| `systemdJournaldPssKb` | {'int': 1538} |
| `systemdOtherPssKb` | {'int': 1538} |
| `trustAnchorsPssKb` | {'int': 1538} |
| `uaGovernorPssKb` | {'int': 1538} |
| `unrecognizedNodeProcesses` | {'int': 1538} |
| `unrecognizedNodePssKb` | {'int': 1538} |
| `unrecognizedOtherPssKb` | {'int': 1538} |
| `webBotAuthPssKb` | {'int': 1538} |
| `websockifyPssKb` | {'int': 1538} |
| `windowRouterPssKb` | {'int': 1538} |
| `x11vncPssKb` | {'int': 1538} |
| `xfcePanelPssKb` | {'int': 1538} |
| `xfwm4PssKb` | {'int': 1538} |
| `xvfbPssKb` | {'int': 1538} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 301} |
| `kind` | {'str': 301} |
| `source` | {'str': 301} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1538 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
