# sandbox_telemetry_parse — 2026-12-31 16:50:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4935946 lines=7030
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3185 |
| `process_role_sample` | 3185 |
| `store_fuse_start` | 648 |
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
| `chromeBrowserPssKb` | {'int': 3185} |
| `chromeGpuPssKb` | {'int': 3185} |
| `chromeOtherPssKb` | {'int': 3185} |
| `chromeProcesses` | {'int': 3185} |
| `chromeProfiles` | {'int': 3185} |
| `chromeRendererMaxPssKb` | {'int': 3185} |
| `chromeRendererPssKb` | {'int': 3185} |
| `chromeRenderers` | {'int': 3185} |
| `chromeTabs` | {'int': 3185} |
| `chromeTabsProbedProfiles` | {'int': 3185} |
| `chromeUtilityPssKb` | {'int': 3185} |
| `desktopPssKb` | {'int': 3185} |
| `hostPssKb` | {'int': 3185} |
| `initMode` | {'str': 3185} |
| `kind` | {'str': 3185} |
| `memAvailableKb` | {'int': 3185} |
| `memTotalKb` | {'int': 3185} |
| `memoryTuning` | {'bool': 3185} |
| `otherPssKb` | {'int': 3185} |
| `processes` | {'int': 3185} |
| `pssFallbackProcesses` | {'int': 3185} |
| `pssShmemKb` | {'int': 3185} |
| `shmemKb` | {'int': 3185} |
| `systemdProcesses` | {'int': 3185} |
| `systemdPssKb` | {'int': 3185} |
| `tmpfsDevShmKb` | {'int': 3185} |
| `tmpfsOtherKb` | {'int': 3185} |
| `tmpfsRunKb` | {'int': 3185} |
| `tmpfsRunUserKb` | {'int': 3185} |
| `tmpfsTailnetKb` | {'int': 3185} |
| `tmpfsTotalUsedKb` | {'int': 3185} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3185} |
| `boundedLogPssKb` | {'int': 3185} |
| `boxNodeOtherPssKb` | {'int': 3185} |
| `boxSystemPssKb` | {'int': 3185} |
| `cookiePersistPssKb` | {'int': 3185} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3185} |
| `desktopOtherPssKb` | {'int': 3185} |
| `egressTunnelPssKb` | {'int': 3185} |
| `execDaemonPrimaryPssKb` | {'int': 3185} |
| `execDaemonWindowProcesses` | {'int': 3185} |
| `execDaemonWindowPssKb` | {'int': 3185} |
| `exitWatchPssKb` | {'int': 3185} |
| `kind` | {'str': 3185} |
| `memoryTuning` | {'bool': 3185} |
| `memoryWatchPssKb` | {'int': 3185} |
| `picomPssKb` | {'int': 3185} |
| `playwrightServerPssKb` | {'int': 3185} |
| `playwrightWorkerPssKb` | {'int': 3185} |
| `sandHostPssKb` | {'int': 3185} |
| `sessionSyncPssKb` | {'int': 3185} |
| `storeFusePssKb` | {'int': 3185} |
| `supervisorPssKb` | {'int': 3185} |
| `systemdJournaldPssKb` | {'int': 3185} |
| `systemdOtherPssKb` | {'int': 3185} |
| `trustAnchorsPssKb` | {'int': 3185} |
| `uaGovernorPssKb` | {'int': 3185} |
| `unrecognizedNodeProcesses` | {'int': 3185} |
| `unrecognizedNodePssKb` | {'int': 3185} |
| `unrecognizedOtherPssKb` | {'int': 3185} |
| `webBotAuthPssKb` | {'int': 3185} |
| `websockifyPssKb` | {'int': 3185} |
| `windowRouterPssKb` | {'int': 3185} |
| `x11vncPssKb` | {'int': 3185} |
| `xfcePanelPssKb` | {'int': 3185} |
| `xfwm4PssKb` | {'int': 3185} |
| `xvfbPssKb` | {'int': 3185} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 648} |
| `kind` | {'str': 648} |
| `source` | {'str': 648} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3185 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
