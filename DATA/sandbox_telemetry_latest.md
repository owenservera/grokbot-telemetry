# sandbox_telemetry_parse — 2026-12-29 16:21:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1735966 lines=2477
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1120 |
| `process_role_sample` | 1120 |
| `store_fuse_start` | 229 |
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
| `chromeBrowserPssKb` | {'int': 1120} |
| `chromeGpuPssKb` | {'int': 1120} |
| `chromeOtherPssKb` | {'int': 1120} |
| `chromeProcesses` | {'int': 1120} |
| `chromeProfiles` | {'int': 1120} |
| `chromeRendererMaxPssKb` | {'int': 1120} |
| `chromeRendererPssKb` | {'int': 1120} |
| `chromeRenderers` | {'int': 1120} |
| `chromeTabs` | {'int': 1120} |
| `chromeTabsProbedProfiles` | {'int': 1120} |
| `chromeUtilityPssKb` | {'int': 1120} |
| `desktopPssKb` | {'int': 1120} |
| `hostPssKb` | {'int': 1120} |
| `initMode` | {'str': 1120} |
| `kind` | {'str': 1120} |
| `memAvailableKb` | {'int': 1120} |
| `memTotalKb` | {'int': 1120} |
| `memoryTuning` | {'bool': 1120} |
| `otherPssKb` | {'int': 1120} |
| `processes` | {'int': 1120} |
| `pssFallbackProcesses` | {'int': 1120} |
| `pssShmemKb` | {'int': 1120} |
| `shmemKb` | {'int': 1120} |
| `systemdProcesses` | {'int': 1120} |
| `systemdPssKb` | {'int': 1120} |
| `tmpfsDevShmKb` | {'int': 1120} |
| `tmpfsOtherKb` | {'int': 1120} |
| `tmpfsRunKb` | {'int': 1120} |
| `tmpfsRunUserKb` | {'int': 1120} |
| `tmpfsTailnetKb` | {'int': 1120} |
| `tmpfsTotalUsedKb` | {'int': 1120} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1120} |
| `boundedLogPssKb` | {'int': 1120} |
| `boxNodeOtherPssKb` | {'int': 1120} |
| `boxSystemPssKb` | {'int': 1120} |
| `cookiePersistPssKb` | {'int': 1120} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1120} |
| `desktopOtherPssKb` | {'int': 1120} |
| `egressTunnelPssKb` | {'int': 1120} |
| `execDaemonPrimaryPssKb` | {'int': 1120} |
| `execDaemonWindowProcesses` | {'int': 1120} |
| `execDaemonWindowPssKb` | {'int': 1120} |
| `exitWatchPssKb` | {'int': 1120} |
| `kind` | {'str': 1120} |
| `memoryTuning` | {'bool': 1120} |
| `memoryWatchPssKb` | {'int': 1120} |
| `picomPssKb` | {'int': 1120} |
| `playwrightServerPssKb` | {'int': 1120} |
| `playwrightWorkerPssKb` | {'int': 1120} |
| `sandHostPssKb` | {'int': 1120} |
| `sessionSyncPssKb` | {'int': 1120} |
| `storeFusePssKb` | {'int': 1120} |
| `supervisorPssKb` | {'int': 1120} |
| `systemdJournaldPssKb` | {'int': 1120} |
| `systemdOtherPssKb` | {'int': 1120} |
| `trustAnchorsPssKb` | {'int': 1120} |
| `uaGovernorPssKb` | {'int': 1120} |
| `unrecognizedNodeProcesses` | {'int': 1120} |
| `unrecognizedNodePssKb` | {'int': 1120} |
| `unrecognizedOtherPssKb` | {'int': 1120} |
| `webBotAuthPssKb` | {'int': 1120} |
| `websockifyPssKb` | {'int': 1120} |
| `windowRouterPssKb` | {'int': 1120} |
| `x11vncPssKb` | {'int': 1120} |
| `xfcePanelPssKb` | {'int': 1120} |
| `xfwm4PssKb` | {'int': 1120} |
| `xvfbPssKb` | {'int': 1120} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 229} |
| `kind` | {'str': 229} |
| `source` | {'str': 229} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1120 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
