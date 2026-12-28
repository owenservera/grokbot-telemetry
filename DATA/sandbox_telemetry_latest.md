# sandbox_telemetry_parse — 2026-12-28 17:13:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=195736 lines=283
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 126 |
| `process_role_sample` | 126 |
| `store_fuse_start` | 23 |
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
| `chromeBrowserPssKb` | {'int': 126} |
| `chromeGpuPssKb` | {'int': 126} |
| `chromeOtherPssKb` | {'int': 126} |
| `chromeProcesses` | {'int': 126} |
| `chromeProfiles` | {'int': 126} |
| `chromeRendererMaxPssKb` | {'int': 126} |
| `chromeRendererPssKb` | {'int': 126} |
| `chromeRenderers` | {'int': 126} |
| `chromeTabs` | {'int': 126} |
| `chromeTabsProbedProfiles` | {'int': 126} |
| `chromeUtilityPssKb` | {'int': 126} |
| `desktopPssKb` | {'int': 126} |
| `hostPssKb` | {'int': 126} |
| `initMode` | {'str': 126} |
| `kind` | {'str': 126} |
| `memAvailableKb` | {'int': 126} |
| `memTotalKb` | {'int': 126} |
| `memoryTuning` | {'bool': 126} |
| `otherPssKb` | {'int': 126} |
| `processes` | {'int': 126} |
| `pssFallbackProcesses` | {'int': 126} |
| `pssShmemKb` | {'int': 126} |
| `shmemKb` | {'int': 126} |
| `systemdProcesses` | {'int': 126} |
| `systemdPssKb` | {'int': 126} |
| `tmpfsDevShmKb` | {'int': 126} |
| `tmpfsOtherKb` | {'int': 126} |
| `tmpfsRunKb` | {'int': 126} |
| `tmpfsRunUserKb` | {'int': 126} |
| `tmpfsTailnetKb` | {'int': 126} |
| `tmpfsTotalUsedKb` | {'int': 126} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 126} |
| `boundedLogPssKb` | {'int': 126} |
| `boxNodeOtherPssKb` | {'int': 126} |
| `boxSystemPssKb` | {'int': 126} |
| `cookiePersistPssKb` | {'int': 126} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 126} |
| `desktopOtherPssKb` | {'int': 126} |
| `egressTunnelPssKb` | {'int': 126} |
| `execDaemonPrimaryPssKb` | {'int': 126} |
| `execDaemonWindowProcesses` | {'int': 126} |
| `execDaemonWindowPssKb` | {'int': 126} |
| `exitWatchPssKb` | {'int': 126} |
| `kind` | {'str': 126} |
| `memoryTuning` | {'bool': 126} |
| `memoryWatchPssKb` | {'int': 126} |
| `picomPssKb` | {'int': 126} |
| `playwrightServerPssKb` | {'int': 126} |
| `playwrightWorkerPssKb` | {'int': 126} |
| `sandHostPssKb` | {'int': 126} |
| `sessionSyncPssKb` | {'int': 126} |
| `storeFusePssKb` | {'int': 126} |
| `supervisorPssKb` | {'int': 126} |
| `systemdJournaldPssKb` | {'int': 126} |
| `systemdOtherPssKb` | {'int': 126} |
| `trustAnchorsPssKb` | {'int': 126} |
| `uaGovernorPssKb` | {'int': 126} |
| `unrecognizedNodeProcesses` | {'int': 126} |
| `unrecognizedNodePssKb` | {'int': 126} |
| `unrecognizedOtherPssKb` | {'int': 126} |
| `webBotAuthPssKb` | {'int': 126} |
| `websockifyPssKb` | {'int': 126} |
| `windowRouterPssKb` | {'int': 126} |
| `x11vncPssKb` | {'int': 126} |
| `xfcePanelPssKb` | {'int': 126} |
| `xfwm4PssKb` | {'int': 126} |
| `xvfbPssKb` | {'int': 126} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 23} |
| `kind` | {'str': 23} |
| `source` | {'str': 23} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=126 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
