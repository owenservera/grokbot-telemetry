# sandbox_telemetry_parse — 2026-12-30 22:50:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3772885 lines=5364
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2435 |
| `process_role_sample` | 2435 |
| `store_fuse_start` | 482 |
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
| `chromeBrowserPssKb` | {'int': 2435} |
| `chromeGpuPssKb` | {'int': 2435} |
| `chromeOtherPssKb` | {'int': 2435} |
| `chromeProcesses` | {'int': 2435} |
| `chromeProfiles` | {'int': 2435} |
| `chromeRendererMaxPssKb` | {'int': 2435} |
| `chromeRendererPssKb` | {'int': 2435} |
| `chromeRenderers` | {'int': 2435} |
| `chromeTabs` | {'int': 2435} |
| `chromeTabsProbedProfiles` | {'int': 2435} |
| `chromeUtilityPssKb` | {'int': 2435} |
| `desktopPssKb` | {'int': 2435} |
| `hostPssKb` | {'int': 2435} |
| `initMode` | {'str': 2435} |
| `kind` | {'str': 2435} |
| `memAvailableKb` | {'int': 2435} |
| `memTotalKb` | {'int': 2435} |
| `memoryTuning` | {'bool': 2435} |
| `otherPssKb` | {'int': 2435} |
| `processes` | {'int': 2435} |
| `pssFallbackProcesses` | {'int': 2435} |
| `pssShmemKb` | {'int': 2435} |
| `shmemKb` | {'int': 2435} |
| `systemdProcesses` | {'int': 2435} |
| `systemdPssKb` | {'int': 2435} |
| `tmpfsDevShmKb` | {'int': 2435} |
| `tmpfsOtherKb` | {'int': 2435} |
| `tmpfsRunKb` | {'int': 2435} |
| `tmpfsRunUserKb` | {'int': 2435} |
| `tmpfsTailnetKb` | {'int': 2435} |
| `tmpfsTotalUsedKb` | {'int': 2435} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2435} |
| `boundedLogPssKb` | {'int': 2435} |
| `boxNodeOtherPssKb` | {'int': 2435} |
| `boxSystemPssKb` | {'int': 2435} |
| `cookiePersistPssKb` | {'int': 2435} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2435} |
| `desktopOtherPssKb` | {'int': 2435} |
| `egressTunnelPssKb` | {'int': 2435} |
| `execDaemonPrimaryPssKb` | {'int': 2435} |
| `execDaemonWindowProcesses` | {'int': 2435} |
| `execDaemonWindowPssKb` | {'int': 2435} |
| `exitWatchPssKb` | {'int': 2435} |
| `kind` | {'str': 2435} |
| `memoryTuning` | {'bool': 2435} |
| `memoryWatchPssKb` | {'int': 2435} |
| `picomPssKb` | {'int': 2435} |
| `playwrightServerPssKb` | {'int': 2435} |
| `playwrightWorkerPssKb` | {'int': 2435} |
| `sandHostPssKb` | {'int': 2435} |
| `sessionSyncPssKb` | {'int': 2435} |
| `storeFusePssKb` | {'int': 2435} |
| `supervisorPssKb` | {'int': 2435} |
| `systemdJournaldPssKb` | {'int': 2435} |
| `systemdOtherPssKb` | {'int': 2435} |
| `trustAnchorsPssKb` | {'int': 2435} |
| `uaGovernorPssKb` | {'int': 2435} |
| `unrecognizedNodeProcesses` | {'int': 2435} |
| `unrecognizedNodePssKb` | {'int': 2435} |
| `unrecognizedOtherPssKb` | {'int': 2435} |
| `webBotAuthPssKb` | {'int': 2435} |
| `websockifyPssKb` | {'int': 2435} |
| `windowRouterPssKb` | {'int': 2435} |
| `x11vncPssKb` | {'int': 2435} |
| `xfcePanelPssKb` | {'int': 2435} |
| `xfwm4PssKb` | {'int': 2435} |
| `xvfbPssKb` | {'int': 2435} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 482} |
| `kind` | {'str': 482} |
| `source` | {'str': 482} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2435 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
