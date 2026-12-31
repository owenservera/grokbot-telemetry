# sandbox_telemetry_parse — 2026-12-31 06:49:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4287479 lines=6098
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2767 |
| `process_role_sample` | 2767 |
| `store_fuse_start` | 552 |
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
| `chromeBrowserPssKb` | {'int': 2767} |
| `chromeGpuPssKb` | {'int': 2767} |
| `chromeOtherPssKb` | {'int': 2767} |
| `chromeProcesses` | {'int': 2767} |
| `chromeProfiles` | {'int': 2767} |
| `chromeRendererMaxPssKb` | {'int': 2767} |
| `chromeRendererPssKb` | {'int': 2767} |
| `chromeRenderers` | {'int': 2767} |
| `chromeTabs` | {'int': 2767} |
| `chromeTabsProbedProfiles` | {'int': 2767} |
| `chromeUtilityPssKb` | {'int': 2767} |
| `desktopPssKb` | {'int': 2767} |
| `hostPssKb` | {'int': 2767} |
| `initMode` | {'str': 2767} |
| `kind` | {'str': 2767} |
| `memAvailableKb` | {'int': 2767} |
| `memTotalKb` | {'int': 2767} |
| `memoryTuning` | {'bool': 2767} |
| `otherPssKb` | {'int': 2767} |
| `processes` | {'int': 2767} |
| `pssFallbackProcesses` | {'int': 2767} |
| `pssShmemKb` | {'int': 2767} |
| `shmemKb` | {'int': 2767} |
| `systemdProcesses` | {'int': 2767} |
| `systemdPssKb` | {'int': 2767} |
| `tmpfsDevShmKb` | {'int': 2767} |
| `tmpfsOtherKb` | {'int': 2767} |
| `tmpfsRunKb` | {'int': 2767} |
| `tmpfsRunUserKb` | {'int': 2767} |
| `tmpfsTailnetKb` | {'int': 2767} |
| `tmpfsTotalUsedKb` | {'int': 2767} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2767} |
| `boundedLogPssKb` | {'int': 2767} |
| `boxNodeOtherPssKb` | {'int': 2767} |
| `boxSystemPssKb` | {'int': 2767} |
| `cookiePersistPssKb` | {'int': 2767} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2767} |
| `desktopOtherPssKb` | {'int': 2767} |
| `egressTunnelPssKb` | {'int': 2767} |
| `execDaemonPrimaryPssKb` | {'int': 2767} |
| `execDaemonWindowProcesses` | {'int': 2767} |
| `execDaemonWindowPssKb` | {'int': 2767} |
| `exitWatchPssKb` | {'int': 2767} |
| `kind` | {'str': 2767} |
| `memoryTuning` | {'bool': 2767} |
| `memoryWatchPssKb` | {'int': 2767} |
| `picomPssKb` | {'int': 2767} |
| `playwrightServerPssKb` | {'int': 2767} |
| `playwrightWorkerPssKb` | {'int': 2767} |
| `sandHostPssKb` | {'int': 2767} |
| `sessionSyncPssKb` | {'int': 2767} |
| `storeFusePssKb` | {'int': 2767} |
| `supervisorPssKb` | {'int': 2767} |
| `systemdJournaldPssKb` | {'int': 2767} |
| `systemdOtherPssKb` | {'int': 2767} |
| `trustAnchorsPssKb` | {'int': 2767} |
| `uaGovernorPssKb` | {'int': 2767} |
| `unrecognizedNodeProcesses` | {'int': 2767} |
| `unrecognizedNodePssKb` | {'int': 2767} |
| `unrecognizedOtherPssKb` | {'int': 2767} |
| `webBotAuthPssKb` | {'int': 2767} |
| `websockifyPssKb` | {'int': 2767} |
| `windowRouterPssKb` | {'int': 2767} |
| `x11vncPssKb` | {'int': 2767} |
| `xfcePanelPssKb` | {'int': 2767} |
| `xfwm4PssKb` | {'int': 2767} |
| `xvfbPssKb` | {'int': 2767} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 552} |
| `kind` | {'str': 552} |
| `source` | {'str': 552} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2767 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
