# sandbox_telemetry_parse — 2026-12-31 10:51:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4544851 lines=6466
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2933 |
| `process_role_sample` | 2933 |
| `store_fuse_start` | 588 |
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
| `chromeBrowserPssKb` | {'int': 2933} |
| `chromeGpuPssKb` | {'int': 2933} |
| `chromeOtherPssKb` | {'int': 2933} |
| `chromeProcesses` | {'int': 2933} |
| `chromeProfiles` | {'int': 2933} |
| `chromeRendererMaxPssKb` | {'int': 2933} |
| `chromeRendererPssKb` | {'int': 2933} |
| `chromeRenderers` | {'int': 2933} |
| `chromeTabs` | {'int': 2933} |
| `chromeTabsProbedProfiles` | {'int': 2933} |
| `chromeUtilityPssKb` | {'int': 2933} |
| `desktopPssKb` | {'int': 2933} |
| `hostPssKb` | {'int': 2933} |
| `initMode` | {'str': 2933} |
| `kind` | {'str': 2933} |
| `memAvailableKb` | {'int': 2933} |
| `memTotalKb` | {'int': 2933} |
| `memoryTuning` | {'bool': 2933} |
| `otherPssKb` | {'int': 2933} |
| `processes` | {'int': 2933} |
| `pssFallbackProcesses` | {'int': 2933} |
| `pssShmemKb` | {'int': 2933} |
| `shmemKb` | {'int': 2933} |
| `systemdProcesses` | {'int': 2933} |
| `systemdPssKb` | {'int': 2933} |
| `tmpfsDevShmKb` | {'int': 2933} |
| `tmpfsOtherKb` | {'int': 2933} |
| `tmpfsRunKb` | {'int': 2933} |
| `tmpfsRunUserKb` | {'int': 2933} |
| `tmpfsTailnetKb` | {'int': 2933} |
| `tmpfsTotalUsedKb` | {'int': 2933} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2933} |
| `boundedLogPssKb` | {'int': 2933} |
| `boxNodeOtherPssKb` | {'int': 2933} |
| `boxSystemPssKb` | {'int': 2933} |
| `cookiePersistPssKb` | {'int': 2933} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2933} |
| `desktopOtherPssKb` | {'int': 2933} |
| `egressTunnelPssKb` | {'int': 2933} |
| `execDaemonPrimaryPssKb` | {'int': 2933} |
| `execDaemonWindowProcesses` | {'int': 2933} |
| `execDaemonWindowPssKb` | {'int': 2933} |
| `exitWatchPssKb` | {'int': 2933} |
| `kind` | {'str': 2933} |
| `memoryTuning` | {'bool': 2933} |
| `memoryWatchPssKb` | {'int': 2933} |
| `picomPssKb` | {'int': 2933} |
| `playwrightServerPssKb` | {'int': 2933} |
| `playwrightWorkerPssKb` | {'int': 2933} |
| `sandHostPssKb` | {'int': 2933} |
| `sessionSyncPssKb` | {'int': 2933} |
| `storeFusePssKb` | {'int': 2933} |
| `supervisorPssKb` | {'int': 2933} |
| `systemdJournaldPssKb` | {'int': 2933} |
| `systemdOtherPssKb` | {'int': 2933} |
| `trustAnchorsPssKb` | {'int': 2933} |
| `uaGovernorPssKb` | {'int': 2933} |
| `unrecognizedNodeProcesses` | {'int': 2933} |
| `unrecognizedNodePssKb` | {'int': 2933} |
| `unrecognizedOtherPssKb` | {'int': 2933} |
| `webBotAuthPssKb` | {'int': 2933} |
| `websockifyPssKb` | {'int': 2933} |
| `windowRouterPssKb` | {'int': 2933} |
| `x11vncPssKb` | {'int': 2933} |
| `xfcePanelPssKb` | {'int': 2933} |
| `xfwm4PssKb` | {'int': 2933} |
| `xvfbPssKb` | {'int': 2933} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 588} |
| `kind` | {'str': 588} |
| `source` | {'str': 588} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2933 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
