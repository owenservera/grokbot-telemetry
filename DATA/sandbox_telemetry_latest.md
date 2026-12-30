# sandbox_telemetry_parse — 2026-12-30 17:07:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3398957 lines=4827
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2194 |
| `process_role_sample` | 2194 |
| `store_fuse_start` | 431 |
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
| `chromeBrowserPssKb` | {'int': 2194} |
| `chromeGpuPssKb` | {'int': 2194} |
| `chromeOtherPssKb` | {'int': 2194} |
| `chromeProcesses` | {'int': 2194} |
| `chromeProfiles` | {'int': 2194} |
| `chromeRendererMaxPssKb` | {'int': 2194} |
| `chromeRendererPssKb` | {'int': 2194} |
| `chromeRenderers` | {'int': 2194} |
| `chromeTabs` | {'int': 2194} |
| `chromeTabsProbedProfiles` | {'int': 2194} |
| `chromeUtilityPssKb` | {'int': 2194} |
| `desktopPssKb` | {'int': 2194} |
| `hostPssKb` | {'int': 2194} |
| `initMode` | {'str': 2194} |
| `kind` | {'str': 2194} |
| `memAvailableKb` | {'int': 2194} |
| `memTotalKb` | {'int': 2194} |
| `memoryTuning` | {'bool': 2194} |
| `otherPssKb` | {'int': 2194} |
| `processes` | {'int': 2194} |
| `pssFallbackProcesses` | {'int': 2194} |
| `pssShmemKb` | {'int': 2194} |
| `shmemKb` | {'int': 2194} |
| `systemdProcesses` | {'int': 2194} |
| `systemdPssKb` | {'int': 2194} |
| `tmpfsDevShmKb` | {'int': 2194} |
| `tmpfsOtherKb` | {'int': 2194} |
| `tmpfsRunKb` | {'int': 2194} |
| `tmpfsRunUserKb` | {'int': 2194} |
| `tmpfsTailnetKb` | {'int': 2194} |
| `tmpfsTotalUsedKb` | {'int': 2194} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2194} |
| `boundedLogPssKb` | {'int': 2194} |
| `boxNodeOtherPssKb` | {'int': 2194} |
| `boxSystemPssKb` | {'int': 2194} |
| `cookiePersistPssKb` | {'int': 2194} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2194} |
| `desktopOtherPssKb` | {'int': 2194} |
| `egressTunnelPssKb` | {'int': 2194} |
| `execDaemonPrimaryPssKb` | {'int': 2194} |
| `execDaemonWindowProcesses` | {'int': 2194} |
| `execDaemonWindowPssKb` | {'int': 2194} |
| `exitWatchPssKb` | {'int': 2194} |
| `kind` | {'str': 2194} |
| `memoryTuning` | {'bool': 2194} |
| `memoryWatchPssKb` | {'int': 2194} |
| `picomPssKb` | {'int': 2194} |
| `playwrightServerPssKb` | {'int': 2194} |
| `playwrightWorkerPssKb` | {'int': 2194} |
| `sandHostPssKb` | {'int': 2194} |
| `sessionSyncPssKb` | {'int': 2194} |
| `storeFusePssKb` | {'int': 2194} |
| `supervisorPssKb` | {'int': 2194} |
| `systemdJournaldPssKb` | {'int': 2194} |
| `systemdOtherPssKb` | {'int': 2194} |
| `trustAnchorsPssKb` | {'int': 2194} |
| `uaGovernorPssKb` | {'int': 2194} |
| `unrecognizedNodeProcesses` | {'int': 2194} |
| `unrecognizedNodePssKb` | {'int': 2194} |
| `unrecognizedOtherPssKb` | {'int': 2194} |
| `webBotAuthPssKb` | {'int': 2194} |
| `websockifyPssKb` | {'int': 2194} |
| `windowRouterPssKb` | {'int': 2194} |
| `x11vncPssKb` | {'int': 2194} |
| `xfcePanelPssKb` | {'int': 2194} |
| `xfwm4PssKb` | {'int': 2194} |
| `xvfbPssKb` | {'int': 2194} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 431} |
| `kind` | {'str': 431} |
| `source` | {'str': 431} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2194 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
