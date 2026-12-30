# sandbox_telemetry_parse — 2026-12-30 21:22:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3670397 lines=5216
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2369 |
| `process_role_sample` | 2369 |
| `store_fuse_start` | 468 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2369} |
| `chromeGpuPssKb` | {'int': 2369} |
| `chromeOtherPssKb` | {'int': 2369} |
| `chromeProcesses` | {'int': 2369} |
| `chromeProfiles` | {'int': 2369} |
| `chromeRendererMaxPssKb` | {'int': 2369} |
| `chromeRendererPssKb` | {'int': 2369} |
| `chromeRenderers` | {'int': 2369} |
| `chromeTabs` | {'int': 2369} |
| `chromeTabsProbedProfiles` | {'int': 2369} |
| `chromeUtilityPssKb` | {'int': 2369} |
| `desktopPssKb` | {'int': 2369} |
| `hostPssKb` | {'int': 2369} |
| `initMode` | {'str': 2369} |
| `kind` | {'str': 2369} |
| `memAvailableKb` | {'int': 2369} |
| `memTotalKb` | {'int': 2369} |
| `memoryTuning` | {'bool': 2369} |
| `otherPssKb` | {'int': 2369} |
| `processes` | {'int': 2369} |
| `pssFallbackProcesses` | {'int': 2369} |
| `pssShmemKb` | {'int': 2369} |
| `shmemKb` | {'int': 2369} |
| `systemdProcesses` | {'int': 2369} |
| `systemdPssKb` | {'int': 2369} |
| `tmpfsDevShmKb` | {'int': 2369} |
| `tmpfsOtherKb` | {'int': 2369} |
| `tmpfsRunKb` | {'int': 2369} |
| `tmpfsRunUserKb` | {'int': 2369} |
| `tmpfsTailnetKb` | {'int': 2369} |
| `tmpfsTotalUsedKb` | {'int': 2369} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2369} |
| `boundedLogPssKb` | {'int': 2369} |
| `boxNodeOtherPssKb` | {'int': 2369} |
| `boxSystemPssKb` | {'int': 2369} |
| `cookiePersistPssKb` | {'int': 2369} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2369} |
| `desktopOtherPssKb` | {'int': 2369} |
| `egressTunnelPssKb` | {'int': 2369} |
| `execDaemonPrimaryPssKb` | {'int': 2369} |
| `execDaemonWindowProcesses` | {'int': 2369} |
| `execDaemonWindowPssKb` | {'int': 2369} |
| `exitWatchPssKb` | {'int': 2369} |
| `kind` | {'str': 2369} |
| `memoryTuning` | {'bool': 2369} |
| `memoryWatchPssKb` | {'int': 2369} |
| `picomPssKb` | {'int': 2369} |
| `playwrightServerPssKb` | {'int': 2369} |
| `playwrightWorkerPssKb` | {'int': 2369} |
| `sandHostPssKb` | {'int': 2369} |
| `sessionSyncPssKb` | {'int': 2369} |
| `storeFusePssKb` | {'int': 2369} |
| `supervisorPssKb` | {'int': 2369} |
| `systemdJournaldPssKb` | {'int': 2369} |
| `systemdOtherPssKb` | {'int': 2369} |
| `trustAnchorsPssKb` | {'int': 2369} |
| `uaGovernorPssKb` | {'int': 2369} |
| `unrecognizedNodeProcesses` | {'int': 2369} |
| `unrecognizedNodePssKb` | {'int': 2369} |
| `unrecognizedOtherPssKb` | {'int': 2369} |
| `webBotAuthPssKb` | {'int': 2369} |
| `websockifyPssKb` | {'int': 2369} |
| `windowRouterPssKb` | {'int': 2369} |
| `x11vncPssKb` | {'int': 2369} |
| `xfcePanelPssKb` | {'int': 2369} |
| `xfwm4PssKb` | {'int': 2369} |
| `xvfbPssKb` | {'int': 2369} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 468} |
| `kind` | {'str': 468} |
| `source` | {'str': 468} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2369 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
