# sandbox_telemetry_parse — 2026-12-31 01:21:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3932542 lines=5592
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2538 |
| `process_role_sample` | 2538 |
| `store_fuse_start` | 504 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2538} |
| `chromeGpuPssKb` | {'int': 2538} |
| `chromeOtherPssKb` | {'int': 2538} |
| `chromeProcesses` | {'int': 2538} |
| `chromeProfiles` | {'int': 2538} |
| `chromeRendererMaxPssKb` | {'int': 2538} |
| `chromeRendererPssKb` | {'int': 2538} |
| `chromeRenderers` | {'int': 2538} |
| `chromeTabs` | {'int': 2538} |
| `chromeTabsProbedProfiles` | {'int': 2538} |
| `chromeUtilityPssKb` | {'int': 2538} |
| `desktopPssKb` | {'int': 2538} |
| `hostPssKb` | {'int': 2538} |
| `initMode` | {'str': 2538} |
| `kind` | {'str': 2538} |
| `memAvailableKb` | {'int': 2538} |
| `memTotalKb` | {'int': 2538} |
| `memoryTuning` | {'bool': 2538} |
| `otherPssKb` | {'int': 2538} |
| `processes` | {'int': 2538} |
| `pssFallbackProcesses` | {'int': 2538} |
| `pssShmemKb` | {'int': 2538} |
| `shmemKb` | {'int': 2538} |
| `systemdProcesses` | {'int': 2538} |
| `systemdPssKb` | {'int': 2538} |
| `tmpfsDevShmKb` | {'int': 2538} |
| `tmpfsOtherKb` | {'int': 2538} |
| `tmpfsRunKb` | {'int': 2538} |
| `tmpfsRunUserKb` | {'int': 2538} |
| `tmpfsTailnetKb` | {'int': 2538} |
| `tmpfsTotalUsedKb` | {'int': 2538} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2538} |
| `boundedLogPssKb` | {'int': 2538} |
| `boxNodeOtherPssKb` | {'int': 2538} |
| `boxSystemPssKb` | {'int': 2538} |
| `cookiePersistPssKb` | {'int': 2538} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2538} |
| `desktopOtherPssKb` | {'int': 2538} |
| `egressTunnelPssKb` | {'int': 2538} |
| `execDaemonPrimaryPssKb` | {'int': 2538} |
| `execDaemonWindowProcesses` | {'int': 2538} |
| `execDaemonWindowPssKb` | {'int': 2538} |
| `exitWatchPssKb` | {'int': 2538} |
| `kind` | {'str': 2538} |
| `memoryTuning` | {'bool': 2538} |
| `memoryWatchPssKb` | {'int': 2538} |
| `picomPssKb` | {'int': 2538} |
| `playwrightServerPssKb` | {'int': 2538} |
| `playwrightWorkerPssKb` | {'int': 2538} |
| `sandHostPssKb` | {'int': 2538} |
| `sessionSyncPssKb` | {'int': 2538} |
| `storeFusePssKb` | {'int': 2538} |
| `supervisorPssKb` | {'int': 2538} |
| `systemdJournaldPssKb` | {'int': 2538} |
| `systemdOtherPssKb` | {'int': 2538} |
| `trustAnchorsPssKb` | {'int': 2538} |
| `uaGovernorPssKb` | {'int': 2538} |
| `unrecognizedNodeProcesses` | {'int': 2538} |
| `unrecognizedNodePssKb` | {'int': 2538} |
| `unrecognizedOtherPssKb` | {'int': 2538} |
| `webBotAuthPssKb` | {'int': 2538} |
| `websockifyPssKb` | {'int': 2538} |
| `windowRouterPssKb` | {'int': 2538} |
| `x11vncPssKb` | {'int': 2538} |
| `xfcePanelPssKb` | {'int': 2538} |
| `xfwm4PssKb` | {'int': 2538} |
| `xvfbPssKb` | {'int': 2538} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 504} |
| `kind` | {'str': 504} |
| `source` | {'str': 504} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2538 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
