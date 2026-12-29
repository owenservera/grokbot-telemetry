# sandbox_telemetry_parse — 2026-12-29 09:33:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1298655 lines=1847
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 838 |
| `process_role_sample` | 838 |
| `store_fuse_start` | 163 |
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
| `chromeBrowserPssKb` | {'int': 838} |
| `chromeGpuPssKb` | {'int': 838} |
| `chromeOtherPssKb` | {'int': 838} |
| `chromeProcesses` | {'int': 838} |
| `chromeProfiles` | {'int': 838} |
| `chromeRendererMaxPssKb` | {'int': 838} |
| `chromeRendererPssKb` | {'int': 838} |
| `chromeRenderers` | {'int': 838} |
| `chromeTabs` | {'int': 838} |
| `chromeTabsProbedProfiles` | {'int': 838} |
| `chromeUtilityPssKb` | {'int': 838} |
| `desktopPssKb` | {'int': 838} |
| `hostPssKb` | {'int': 838} |
| `initMode` | {'str': 838} |
| `kind` | {'str': 838} |
| `memAvailableKb` | {'int': 838} |
| `memTotalKb` | {'int': 838} |
| `memoryTuning` | {'bool': 838} |
| `otherPssKb` | {'int': 838} |
| `processes` | {'int': 838} |
| `pssFallbackProcesses` | {'int': 838} |
| `pssShmemKb` | {'int': 838} |
| `shmemKb` | {'int': 838} |
| `systemdProcesses` | {'int': 838} |
| `systemdPssKb` | {'int': 838} |
| `tmpfsDevShmKb` | {'int': 838} |
| `tmpfsOtherKb` | {'int': 838} |
| `tmpfsRunKb` | {'int': 838} |
| `tmpfsRunUserKb` | {'int': 838} |
| `tmpfsTailnetKb` | {'int': 838} |
| `tmpfsTotalUsedKb` | {'int': 838} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 838} |
| `boundedLogPssKb` | {'int': 838} |
| `boxNodeOtherPssKb` | {'int': 838} |
| `boxSystemPssKb` | {'int': 838} |
| `cookiePersistPssKb` | {'int': 838} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 838} |
| `desktopOtherPssKb` | {'int': 838} |
| `egressTunnelPssKb` | {'int': 838} |
| `execDaemonPrimaryPssKb` | {'int': 838} |
| `execDaemonWindowProcesses` | {'int': 838} |
| `execDaemonWindowPssKb` | {'int': 838} |
| `exitWatchPssKb` | {'int': 838} |
| `kind` | {'str': 838} |
| `memoryTuning` | {'bool': 838} |
| `memoryWatchPssKb` | {'int': 838} |
| `picomPssKb` | {'int': 838} |
| `playwrightServerPssKb` | {'int': 838} |
| `playwrightWorkerPssKb` | {'int': 838} |
| `sandHostPssKb` | {'int': 838} |
| `sessionSyncPssKb` | {'int': 838} |
| `storeFusePssKb` | {'int': 838} |
| `supervisorPssKb` | {'int': 838} |
| `systemdJournaldPssKb` | {'int': 838} |
| `systemdOtherPssKb` | {'int': 838} |
| `trustAnchorsPssKb` | {'int': 838} |
| `uaGovernorPssKb` | {'int': 838} |
| `unrecognizedNodeProcesses` | {'int': 838} |
| `unrecognizedNodePssKb` | {'int': 838} |
| `unrecognizedOtherPssKb` | {'int': 838} |
| `webBotAuthPssKb` | {'int': 838} |
| `websockifyPssKb` | {'int': 838} |
| `windowRouterPssKb` | {'int': 838} |
| `x11vncPssKb` | {'int': 838} |
| `xfcePanelPssKb` | {'int': 838} |
| `xfwm4PssKb` | {'int': 838} |
| `xvfbPssKb` | {'int': 838} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 163} |
| `kind` | {'str': 163} |
| `source` | {'str': 163} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=838 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
