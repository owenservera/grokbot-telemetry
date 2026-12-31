# sandbox_telemetry_parse — 2026-12-31 15:48:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4873756 lines=6939
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3145 |
| `process_role_sample` | 3145 |
| `store_fuse_start` | 637 |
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
| `chromeBrowserPssKb` | {'int': 3145} |
| `chromeGpuPssKb` | {'int': 3145} |
| `chromeOtherPssKb` | {'int': 3145} |
| `chromeProcesses` | {'int': 3145} |
| `chromeProfiles` | {'int': 3145} |
| `chromeRendererMaxPssKb` | {'int': 3145} |
| `chromeRendererPssKb` | {'int': 3145} |
| `chromeRenderers` | {'int': 3145} |
| `chromeTabs` | {'int': 3145} |
| `chromeTabsProbedProfiles` | {'int': 3145} |
| `chromeUtilityPssKb` | {'int': 3145} |
| `desktopPssKb` | {'int': 3145} |
| `hostPssKb` | {'int': 3145} |
| `initMode` | {'str': 3145} |
| `kind` | {'str': 3145} |
| `memAvailableKb` | {'int': 3145} |
| `memTotalKb` | {'int': 3145} |
| `memoryTuning` | {'bool': 3145} |
| `otherPssKb` | {'int': 3145} |
| `processes` | {'int': 3145} |
| `pssFallbackProcesses` | {'int': 3145} |
| `pssShmemKb` | {'int': 3145} |
| `shmemKb` | {'int': 3145} |
| `systemdProcesses` | {'int': 3145} |
| `systemdPssKb` | {'int': 3145} |
| `tmpfsDevShmKb` | {'int': 3145} |
| `tmpfsOtherKb` | {'int': 3145} |
| `tmpfsRunKb` | {'int': 3145} |
| `tmpfsRunUserKb` | {'int': 3145} |
| `tmpfsTailnetKb` | {'int': 3145} |
| `tmpfsTotalUsedKb` | {'int': 3145} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3145} |
| `boundedLogPssKb` | {'int': 3145} |
| `boxNodeOtherPssKb` | {'int': 3145} |
| `boxSystemPssKb` | {'int': 3145} |
| `cookiePersistPssKb` | {'int': 3145} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3145} |
| `desktopOtherPssKb` | {'int': 3145} |
| `egressTunnelPssKb` | {'int': 3145} |
| `execDaemonPrimaryPssKb` | {'int': 3145} |
| `execDaemonWindowProcesses` | {'int': 3145} |
| `execDaemonWindowPssKb` | {'int': 3145} |
| `exitWatchPssKb` | {'int': 3145} |
| `kind` | {'str': 3145} |
| `memoryTuning` | {'bool': 3145} |
| `memoryWatchPssKb` | {'int': 3145} |
| `picomPssKb` | {'int': 3145} |
| `playwrightServerPssKb` | {'int': 3145} |
| `playwrightWorkerPssKb` | {'int': 3145} |
| `sandHostPssKb` | {'int': 3145} |
| `sessionSyncPssKb` | {'int': 3145} |
| `storeFusePssKb` | {'int': 3145} |
| `supervisorPssKb` | {'int': 3145} |
| `systemdJournaldPssKb` | {'int': 3145} |
| `systemdOtherPssKb` | {'int': 3145} |
| `trustAnchorsPssKb` | {'int': 3145} |
| `uaGovernorPssKb` | {'int': 3145} |
| `unrecognizedNodeProcesses` | {'int': 3145} |
| `unrecognizedNodePssKb` | {'int': 3145} |
| `unrecognizedOtherPssKb` | {'int': 3145} |
| `webBotAuthPssKb` | {'int': 3145} |
| `websockifyPssKb` | {'int': 3145} |
| `windowRouterPssKb` | {'int': 3145} |
| `x11vncPssKb` | {'int': 3145} |
| `xfcePanelPssKb` | {'int': 3145} |
| `xfwm4PssKb` | {'int': 3145} |
| `xvfbPssKb` | {'int': 3145} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 637} |
| `kind` | {'str': 637} |
| `source` | {'str': 637} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3145 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
