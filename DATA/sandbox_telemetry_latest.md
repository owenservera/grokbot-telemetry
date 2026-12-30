# sandbox_telemetry_parse — 2026-12-30 20:47:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3633128 lines=5162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2345 |
| `process_role_sample` | 2345 |
| `store_fuse_start` | 462 |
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
| `chromeBrowserPssKb` | {'int': 2345} |
| `chromeGpuPssKb` | {'int': 2345} |
| `chromeOtherPssKb` | {'int': 2345} |
| `chromeProcesses` | {'int': 2345} |
| `chromeProfiles` | {'int': 2345} |
| `chromeRendererMaxPssKb` | {'int': 2345} |
| `chromeRendererPssKb` | {'int': 2345} |
| `chromeRenderers` | {'int': 2345} |
| `chromeTabs` | {'int': 2345} |
| `chromeTabsProbedProfiles` | {'int': 2345} |
| `chromeUtilityPssKb` | {'int': 2345} |
| `desktopPssKb` | {'int': 2345} |
| `hostPssKb` | {'int': 2345} |
| `initMode` | {'str': 2345} |
| `kind` | {'str': 2345} |
| `memAvailableKb` | {'int': 2345} |
| `memTotalKb` | {'int': 2345} |
| `memoryTuning` | {'bool': 2345} |
| `otherPssKb` | {'int': 2345} |
| `processes` | {'int': 2345} |
| `pssFallbackProcesses` | {'int': 2345} |
| `pssShmemKb` | {'int': 2345} |
| `shmemKb` | {'int': 2345} |
| `systemdProcesses` | {'int': 2345} |
| `systemdPssKb` | {'int': 2345} |
| `tmpfsDevShmKb` | {'int': 2345} |
| `tmpfsOtherKb` | {'int': 2345} |
| `tmpfsRunKb` | {'int': 2345} |
| `tmpfsRunUserKb` | {'int': 2345} |
| `tmpfsTailnetKb` | {'int': 2345} |
| `tmpfsTotalUsedKb` | {'int': 2345} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2345} |
| `boundedLogPssKb` | {'int': 2345} |
| `boxNodeOtherPssKb` | {'int': 2345} |
| `boxSystemPssKb` | {'int': 2345} |
| `cookiePersistPssKb` | {'int': 2345} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2345} |
| `desktopOtherPssKb` | {'int': 2345} |
| `egressTunnelPssKb` | {'int': 2345} |
| `execDaemonPrimaryPssKb` | {'int': 2345} |
| `execDaemonWindowProcesses` | {'int': 2345} |
| `execDaemonWindowPssKb` | {'int': 2345} |
| `exitWatchPssKb` | {'int': 2345} |
| `kind` | {'str': 2345} |
| `memoryTuning` | {'bool': 2345} |
| `memoryWatchPssKb` | {'int': 2345} |
| `picomPssKb` | {'int': 2345} |
| `playwrightServerPssKb` | {'int': 2345} |
| `playwrightWorkerPssKb` | {'int': 2345} |
| `sandHostPssKb` | {'int': 2345} |
| `sessionSyncPssKb` | {'int': 2345} |
| `storeFusePssKb` | {'int': 2345} |
| `supervisorPssKb` | {'int': 2345} |
| `systemdJournaldPssKb` | {'int': 2345} |
| `systemdOtherPssKb` | {'int': 2345} |
| `trustAnchorsPssKb` | {'int': 2345} |
| `uaGovernorPssKb` | {'int': 2345} |
| `unrecognizedNodeProcesses` | {'int': 2345} |
| `unrecognizedNodePssKb` | {'int': 2345} |
| `unrecognizedOtherPssKb` | {'int': 2345} |
| `webBotAuthPssKb` | {'int': 2345} |
| `websockifyPssKb` | {'int': 2345} |
| `windowRouterPssKb` | {'int': 2345} |
| `x11vncPssKb` | {'int': 2345} |
| `xfcePanelPssKb` | {'int': 2345} |
| `xfwm4PssKb` | {'int': 2345} |
| `xvfbPssKb` | {'int': 2345} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 462} |
| `kind` | {'str': 462} |
| `source` | {'str': 462} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2345 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
