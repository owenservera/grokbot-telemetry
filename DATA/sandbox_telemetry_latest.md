# sandbox_telemetry_parse — 2026-12-30 23:31:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3822377 lines=5433
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2467 |
| `process_role_sample` | 2467 |
| `store_fuse_start` | 487 |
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
| `chromeBrowserPssKb` | {'int': 2467} |
| `chromeGpuPssKb` | {'int': 2467} |
| `chromeOtherPssKb` | {'int': 2467} |
| `chromeProcesses` | {'int': 2467} |
| `chromeProfiles` | {'int': 2467} |
| `chromeRendererMaxPssKb` | {'int': 2467} |
| `chromeRendererPssKb` | {'int': 2467} |
| `chromeRenderers` | {'int': 2467} |
| `chromeTabs` | {'int': 2467} |
| `chromeTabsProbedProfiles` | {'int': 2467} |
| `chromeUtilityPssKb` | {'int': 2467} |
| `desktopPssKb` | {'int': 2467} |
| `hostPssKb` | {'int': 2467} |
| `initMode` | {'str': 2467} |
| `kind` | {'str': 2467} |
| `memAvailableKb` | {'int': 2467} |
| `memTotalKb` | {'int': 2467} |
| `memoryTuning` | {'bool': 2467} |
| `otherPssKb` | {'int': 2467} |
| `processes` | {'int': 2467} |
| `pssFallbackProcesses` | {'int': 2467} |
| `pssShmemKb` | {'int': 2467} |
| `shmemKb` | {'int': 2467} |
| `systemdProcesses` | {'int': 2467} |
| `systemdPssKb` | {'int': 2467} |
| `tmpfsDevShmKb` | {'int': 2467} |
| `tmpfsOtherKb` | {'int': 2467} |
| `tmpfsRunKb` | {'int': 2467} |
| `tmpfsRunUserKb` | {'int': 2467} |
| `tmpfsTailnetKb` | {'int': 2467} |
| `tmpfsTotalUsedKb` | {'int': 2467} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2467} |
| `boundedLogPssKb` | {'int': 2467} |
| `boxNodeOtherPssKb` | {'int': 2467} |
| `boxSystemPssKb` | {'int': 2467} |
| `cookiePersistPssKb` | {'int': 2467} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2467} |
| `desktopOtherPssKb` | {'int': 2467} |
| `egressTunnelPssKb` | {'int': 2467} |
| `execDaemonPrimaryPssKb` | {'int': 2467} |
| `execDaemonWindowProcesses` | {'int': 2467} |
| `execDaemonWindowPssKb` | {'int': 2467} |
| `exitWatchPssKb` | {'int': 2467} |
| `kind` | {'str': 2467} |
| `memoryTuning` | {'bool': 2467} |
| `memoryWatchPssKb` | {'int': 2467} |
| `picomPssKb` | {'int': 2467} |
| `playwrightServerPssKb` | {'int': 2467} |
| `playwrightWorkerPssKb` | {'int': 2467} |
| `sandHostPssKb` | {'int': 2467} |
| `sessionSyncPssKb` | {'int': 2467} |
| `storeFusePssKb` | {'int': 2467} |
| `supervisorPssKb` | {'int': 2467} |
| `systemdJournaldPssKb` | {'int': 2467} |
| `systemdOtherPssKb` | {'int': 2467} |
| `trustAnchorsPssKb` | {'int': 2467} |
| `uaGovernorPssKb` | {'int': 2467} |
| `unrecognizedNodeProcesses` | {'int': 2467} |
| `unrecognizedNodePssKb` | {'int': 2467} |
| `unrecognizedOtherPssKb` | {'int': 2467} |
| `webBotAuthPssKb` | {'int': 2467} |
| `websockifyPssKb` | {'int': 2467} |
| `windowRouterPssKb` | {'int': 2467} |
| `x11vncPssKb` | {'int': 2467} |
| `xfcePanelPssKb` | {'int': 2467} |
| `xfwm4PssKb` | {'int': 2467} |
| `xvfbPssKb` | {'int': 2467} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 487} |
| `kind` | {'str': 487} |
| `source` | {'str': 487} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2467 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
