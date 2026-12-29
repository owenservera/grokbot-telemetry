# sandbox_telemetry_parse — 2026-12-29 19:30:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1958438 lines=2785
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1264 |
| `process_role_sample` | 1264 |
| `store_fuse_start` | 249 |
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
| `chromeBrowserPssKb` | {'int': 1264} |
| `chromeGpuPssKb` | {'int': 1264} |
| `chromeOtherPssKb` | {'int': 1264} |
| `chromeProcesses` | {'int': 1264} |
| `chromeProfiles` | {'int': 1264} |
| `chromeRendererMaxPssKb` | {'int': 1264} |
| `chromeRendererPssKb` | {'int': 1264} |
| `chromeRenderers` | {'int': 1264} |
| `chromeTabs` | {'int': 1264} |
| `chromeTabsProbedProfiles` | {'int': 1264} |
| `chromeUtilityPssKb` | {'int': 1264} |
| `desktopPssKb` | {'int': 1264} |
| `hostPssKb` | {'int': 1264} |
| `initMode` | {'str': 1264} |
| `kind` | {'str': 1264} |
| `memAvailableKb` | {'int': 1264} |
| `memTotalKb` | {'int': 1264} |
| `memoryTuning` | {'bool': 1264} |
| `otherPssKb` | {'int': 1264} |
| `processes` | {'int': 1264} |
| `pssFallbackProcesses` | {'int': 1264} |
| `pssShmemKb` | {'int': 1264} |
| `shmemKb` | {'int': 1264} |
| `systemdProcesses` | {'int': 1264} |
| `systemdPssKb` | {'int': 1264} |
| `tmpfsDevShmKb` | {'int': 1264} |
| `tmpfsOtherKb` | {'int': 1264} |
| `tmpfsRunKb` | {'int': 1264} |
| `tmpfsRunUserKb` | {'int': 1264} |
| `tmpfsTailnetKb` | {'int': 1264} |
| `tmpfsTotalUsedKb` | {'int': 1264} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1264} |
| `boundedLogPssKb` | {'int': 1264} |
| `boxNodeOtherPssKb` | {'int': 1264} |
| `boxSystemPssKb` | {'int': 1264} |
| `cookiePersistPssKb` | {'int': 1264} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1264} |
| `desktopOtherPssKb` | {'int': 1264} |
| `egressTunnelPssKb` | {'int': 1264} |
| `execDaemonPrimaryPssKb` | {'int': 1264} |
| `execDaemonWindowProcesses` | {'int': 1264} |
| `execDaemonWindowPssKb` | {'int': 1264} |
| `exitWatchPssKb` | {'int': 1264} |
| `kind` | {'str': 1264} |
| `memoryTuning` | {'bool': 1264} |
| `memoryWatchPssKb` | {'int': 1264} |
| `picomPssKb` | {'int': 1264} |
| `playwrightServerPssKb` | {'int': 1264} |
| `playwrightWorkerPssKb` | {'int': 1264} |
| `sandHostPssKb` | {'int': 1264} |
| `sessionSyncPssKb` | {'int': 1264} |
| `storeFusePssKb` | {'int': 1264} |
| `supervisorPssKb` | {'int': 1264} |
| `systemdJournaldPssKb` | {'int': 1264} |
| `systemdOtherPssKb` | {'int': 1264} |
| `trustAnchorsPssKb` | {'int': 1264} |
| `uaGovernorPssKb` | {'int': 1264} |
| `unrecognizedNodeProcesses` | {'int': 1264} |
| `unrecognizedNodePssKb` | {'int': 1264} |
| `unrecognizedOtherPssKb` | {'int': 1264} |
| `webBotAuthPssKb` | {'int': 1264} |
| `websockifyPssKb` | {'int': 1264} |
| `windowRouterPssKb` | {'int': 1264} |
| `x11vncPssKb` | {'int': 1264} |
| `xfcePanelPssKb` | {'int': 1264} |
| `xfwm4PssKb` | {'int': 1264} |
| `xvfbPssKb` | {'int': 1264} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 249} |
| `kind` | {'str': 249} |
| `source` | {'str': 249} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1264 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
