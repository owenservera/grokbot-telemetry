# sandbox_telemetry_parse — 2026-12-30 16:03:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3322991 lines=4718
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2145 |
| `process_role_sample` | 2145 |
| `store_fuse_start` | 420 |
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
| `chromeBrowserPssKb` | {'int': 2145} |
| `chromeGpuPssKb` | {'int': 2145} |
| `chromeOtherPssKb` | {'int': 2145} |
| `chromeProcesses` | {'int': 2145} |
| `chromeProfiles` | {'int': 2145} |
| `chromeRendererMaxPssKb` | {'int': 2145} |
| `chromeRendererPssKb` | {'int': 2145} |
| `chromeRenderers` | {'int': 2145} |
| `chromeTabs` | {'int': 2145} |
| `chromeTabsProbedProfiles` | {'int': 2145} |
| `chromeUtilityPssKb` | {'int': 2145} |
| `desktopPssKb` | {'int': 2145} |
| `hostPssKb` | {'int': 2145} |
| `initMode` | {'str': 2145} |
| `kind` | {'str': 2145} |
| `memAvailableKb` | {'int': 2145} |
| `memTotalKb` | {'int': 2145} |
| `memoryTuning` | {'bool': 2145} |
| `otherPssKb` | {'int': 2145} |
| `processes` | {'int': 2145} |
| `pssFallbackProcesses` | {'int': 2145} |
| `pssShmemKb` | {'int': 2145} |
| `shmemKb` | {'int': 2145} |
| `systemdProcesses` | {'int': 2145} |
| `systemdPssKb` | {'int': 2145} |
| `tmpfsDevShmKb` | {'int': 2145} |
| `tmpfsOtherKb` | {'int': 2145} |
| `tmpfsRunKb` | {'int': 2145} |
| `tmpfsRunUserKb` | {'int': 2145} |
| `tmpfsTailnetKb` | {'int': 2145} |
| `tmpfsTotalUsedKb` | {'int': 2145} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2145} |
| `boundedLogPssKb` | {'int': 2145} |
| `boxNodeOtherPssKb` | {'int': 2145} |
| `boxSystemPssKb` | {'int': 2145} |
| `cookiePersistPssKb` | {'int': 2145} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2145} |
| `desktopOtherPssKb` | {'int': 2145} |
| `egressTunnelPssKb` | {'int': 2145} |
| `execDaemonPrimaryPssKb` | {'int': 2145} |
| `execDaemonWindowProcesses` | {'int': 2145} |
| `execDaemonWindowPssKb` | {'int': 2145} |
| `exitWatchPssKb` | {'int': 2145} |
| `kind` | {'str': 2145} |
| `memoryTuning` | {'bool': 2145} |
| `memoryWatchPssKb` | {'int': 2145} |
| `picomPssKb` | {'int': 2145} |
| `playwrightServerPssKb` | {'int': 2145} |
| `playwrightWorkerPssKb` | {'int': 2145} |
| `sandHostPssKb` | {'int': 2145} |
| `sessionSyncPssKb` | {'int': 2145} |
| `storeFusePssKb` | {'int': 2145} |
| `supervisorPssKb` | {'int': 2145} |
| `systemdJournaldPssKb` | {'int': 2145} |
| `systemdOtherPssKb` | {'int': 2145} |
| `trustAnchorsPssKb` | {'int': 2145} |
| `uaGovernorPssKb` | {'int': 2145} |
| `unrecognizedNodeProcesses` | {'int': 2145} |
| `unrecognizedNodePssKb` | {'int': 2145} |
| `unrecognizedOtherPssKb` | {'int': 2145} |
| `webBotAuthPssKb` | {'int': 2145} |
| `websockifyPssKb` | {'int': 2145} |
| `windowRouterPssKb` | {'int': 2145} |
| `x11vncPssKb` | {'int': 2145} |
| `xfcePanelPssKb` | {'int': 2145} |
| `xfwm4PssKb` | {'int': 2145} |
| `xvfbPssKb` | {'int': 2145} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 420} |
| `kind` | {'str': 420} |
| `source` | {'str': 420} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2145 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
