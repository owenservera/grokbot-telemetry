# sandbox_telemetry_parse — 2026-12-30 20:32:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3617534 lines=5139
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2335 |
| `process_role_sample` | 2335 |
| `store_fuse_start` | 459 |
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
| `chromeBrowserPssKb` | {'int': 2335} |
| `chromeGpuPssKb` | {'int': 2335} |
| `chromeOtherPssKb` | {'int': 2335} |
| `chromeProcesses` | {'int': 2335} |
| `chromeProfiles` | {'int': 2335} |
| `chromeRendererMaxPssKb` | {'int': 2335} |
| `chromeRendererPssKb` | {'int': 2335} |
| `chromeRenderers` | {'int': 2335} |
| `chromeTabs` | {'int': 2335} |
| `chromeTabsProbedProfiles` | {'int': 2335} |
| `chromeUtilityPssKb` | {'int': 2335} |
| `desktopPssKb` | {'int': 2335} |
| `hostPssKb` | {'int': 2335} |
| `initMode` | {'str': 2335} |
| `kind` | {'str': 2335} |
| `memAvailableKb` | {'int': 2335} |
| `memTotalKb` | {'int': 2335} |
| `memoryTuning` | {'bool': 2335} |
| `otherPssKb` | {'int': 2335} |
| `processes` | {'int': 2335} |
| `pssFallbackProcesses` | {'int': 2335} |
| `pssShmemKb` | {'int': 2335} |
| `shmemKb` | {'int': 2335} |
| `systemdProcesses` | {'int': 2335} |
| `systemdPssKb` | {'int': 2335} |
| `tmpfsDevShmKb` | {'int': 2335} |
| `tmpfsOtherKb` | {'int': 2335} |
| `tmpfsRunKb` | {'int': 2335} |
| `tmpfsRunUserKb` | {'int': 2335} |
| `tmpfsTailnetKb` | {'int': 2335} |
| `tmpfsTotalUsedKb` | {'int': 2335} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2335} |
| `boundedLogPssKb` | {'int': 2335} |
| `boxNodeOtherPssKb` | {'int': 2335} |
| `boxSystemPssKb` | {'int': 2335} |
| `cookiePersistPssKb` | {'int': 2335} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2335} |
| `desktopOtherPssKb` | {'int': 2335} |
| `egressTunnelPssKb` | {'int': 2335} |
| `execDaemonPrimaryPssKb` | {'int': 2335} |
| `execDaemonWindowProcesses` | {'int': 2335} |
| `execDaemonWindowPssKb` | {'int': 2335} |
| `exitWatchPssKb` | {'int': 2335} |
| `kind` | {'str': 2335} |
| `memoryTuning` | {'bool': 2335} |
| `memoryWatchPssKb` | {'int': 2335} |
| `picomPssKb` | {'int': 2335} |
| `playwrightServerPssKb` | {'int': 2335} |
| `playwrightWorkerPssKb` | {'int': 2335} |
| `sandHostPssKb` | {'int': 2335} |
| `sessionSyncPssKb` | {'int': 2335} |
| `storeFusePssKb` | {'int': 2335} |
| `supervisorPssKb` | {'int': 2335} |
| `systemdJournaldPssKb` | {'int': 2335} |
| `systemdOtherPssKb` | {'int': 2335} |
| `trustAnchorsPssKb` | {'int': 2335} |
| `uaGovernorPssKb` | {'int': 2335} |
| `unrecognizedNodeProcesses` | {'int': 2335} |
| `unrecognizedNodePssKb` | {'int': 2335} |
| `unrecognizedOtherPssKb` | {'int': 2335} |
| `webBotAuthPssKb` | {'int': 2335} |
| `websockifyPssKb` | {'int': 2335} |
| `windowRouterPssKb` | {'int': 2335} |
| `x11vncPssKb` | {'int': 2335} |
| `xfcePanelPssKb` | {'int': 2335} |
| `xfwm4PssKb` | {'int': 2335} |
| `xvfbPssKb` | {'int': 2335} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 459} |
| `kind` | {'str': 459} |
| `source` | {'str': 459} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2335 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
