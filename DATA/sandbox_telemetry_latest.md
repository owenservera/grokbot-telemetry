# sandbox_telemetry_parse — 2026-12-31 03:53:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4086330 lines=5816
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2637 |
| `process_role_sample` | 2637 |
| `store_fuse_start` | 530 |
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
| `chromeBrowserPssKb` | {'int': 2637} |
| `chromeGpuPssKb` | {'int': 2637} |
| `chromeOtherPssKb` | {'int': 2637} |
| `chromeProcesses` | {'int': 2637} |
| `chromeProfiles` | {'int': 2637} |
| `chromeRendererMaxPssKb` | {'int': 2637} |
| `chromeRendererPssKb` | {'int': 2637} |
| `chromeRenderers` | {'int': 2637} |
| `chromeTabs` | {'int': 2637} |
| `chromeTabsProbedProfiles` | {'int': 2637} |
| `chromeUtilityPssKb` | {'int': 2637} |
| `desktopPssKb` | {'int': 2637} |
| `hostPssKb` | {'int': 2637} |
| `initMode` | {'str': 2637} |
| `kind` | {'str': 2637} |
| `memAvailableKb` | {'int': 2637} |
| `memTotalKb` | {'int': 2637} |
| `memoryTuning` | {'bool': 2637} |
| `otherPssKb` | {'int': 2637} |
| `processes` | {'int': 2637} |
| `pssFallbackProcesses` | {'int': 2637} |
| `pssShmemKb` | {'int': 2637} |
| `shmemKb` | {'int': 2637} |
| `systemdProcesses` | {'int': 2637} |
| `systemdPssKb` | {'int': 2637} |
| `tmpfsDevShmKb` | {'int': 2637} |
| `tmpfsOtherKb` | {'int': 2637} |
| `tmpfsRunKb` | {'int': 2637} |
| `tmpfsRunUserKb` | {'int': 2637} |
| `tmpfsTailnetKb` | {'int': 2637} |
| `tmpfsTotalUsedKb` | {'int': 2637} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2637} |
| `boundedLogPssKb` | {'int': 2637} |
| `boxNodeOtherPssKb` | {'int': 2637} |
| `boxSystemPssKb` | {'int': 2637} |
| `cookiePersistPssKb` | {'int': 2637} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2637} |
| `desktopOtherPssKb` | {'int': 2637} |
| `egressTunnelPssKb` | {'int': 2637} |
| `execDaemonPrimaryPssKb` | {'int': 2637} |
| `execDaemonWindowProcesses` | {'int': 2637} |
| `execDaemonWindowPssKb` | {'int': 2637} |
| `exitWatchPssKb` | {'int': 2637} |
| `kind` | {'str': 2637} |
| `memoryTuning` | {'bool': 2637} |
| `memoryWatchPssKb` | {'int': 2637} |
| `picomPssKb` | {'int': 2637} |
| `playwrightServerPssKb` | {'int': 2637} |
| `playwrightWorkerPssKb` | {'int': 2637} |
| `sandHostPssKb` | {'int': 2637} |
| `sessionSyncPssKb` | {'int': 2637} |
| `storeFusePssKb` | {'int': 2637} |
| `supervisorPssKb` | {'int': 2637} |
| `systemdJournaldPssKb` | {'int': 2637} |
| `systemdOtherPssKb` | {'int': 2637} |
| `trustAnchorsPssKb` | {'int': 2637} |
| `uaGovernorPssKb` | {'int': 2637} |
| `unrecognizedNodeProcesses` | {'int': 2637} |
| `unrecognizedNodePssKb` | {'int': 2637} |
| `unrecognizedOtherPssKb` | {'int': 2637} |
| `webBotAuthPssKb` | {'int': 2637} |
| `websockifyPssKb` | {'int': 2637} |
| `windowRouterPssKb` | {'int': 2637} |
| `x11vncPssKb` | {'int': 2637} |
| `xfcePanelPssKb` | {'int': 2637} |
| `xfwm4PssKb` | {'int': 2637} |
| `xvfbPssKb` | {'int': 2637} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 530} |
| `kind` | {'str': 530} |
| `source` | {'str': 530} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2637 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
