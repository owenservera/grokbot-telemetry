# sandbox_telemetry_parse — 2026-12-31 05:26:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4193109 lines=5966
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2706 |
| `process_role_sample` | 2706 |
| `store_fuse_start` | 542 |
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
| `chromeBrowserPssKb` | {'int': 2706} |
| `chromeGpuPssKb` | {'int': 2706} |
| `chromeOtherPssKb` | {'int': 2706} |
| `chromeProcesses` | {'int': 2706} |
| `chromeProfiles` | {'int': 2706} |
| `chromeRendererMaxPssKb` | {'int': 2706} |
| `chromeRendererPssKb` | {'int': 2706} |
| `chromeRenderers` | {'int': 2706} |
| `chromeTabs` | {'int': 2706} |
| `chromeTabsProbedProfiles` | {'int': 2706} |
| `chromeUtilityPssKb` | {'int': 2706} |
| `desktopPssKb` | {'int': 2706} |
| `hostPssKb` | {'int': 2706} |
| `initMode` | {'str': 2706} |
| `kind` | {'str': 2706} |
| `memAvailableKb` | {'int': 2706} |
| `memTotalKb` | {'int': 2706} |
| `memoryTuning` | {'bool': 2706} |
| `otherPssKb` | {'int': 2706} |
| `processes` | {'int': 2706} |
| `pssFallbackProcesses` | {'int': 2706} |
| `pssShmemKb` | {'int': 2706} |
| `shmemKb` | {'int': 2706} |
| `systemdProcesses` | {'int': 2706} |
| `systemdPssKb` | {'int': 2706} |
| `tmpfsDevShmKb` | {'int': 2706} |
| `tmpfsOtherKb` | {'int': 2706} |
| `tmpfsRunKb` | {'int': 2706} |
| `tmpfsRunUserKb` | {'int': 2706} |
| `tmpfsTailnetKb` | {'int': 2706} |
| `tmpfsTotalUsedKb` | {'int': 2706} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2706} |
| `boundedLogPssKb` | {'int': 2706} |
| `boxNodeOtherPssKb` | {'int': 2706} |
| `boxSystemPssKb` | {'int': 2706} |
| `cookiePersistPssKb` | {'int': 2706} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2706} |
| `desktopOtherPssKb` | {'int': 2706} |
| `egressTunnelPssKb` | {'int': 2706} |
| `execDaemonPrimaryPssKb` | {'int': 2706} |
| `execDaemonWindowProcesses` | {'int': 2706} |
| `execDaemonWindowPssKb` | {'int': 2706} |
| `exitWatchPssKb` | {'int': 2706} |
| `kind` | {'str': 2706} |
| `memoryTuning` | {'bool': 2706} |
| `memoryWatchPssKb` | {'int': 2706} |
| `picomPssKb` | {'int': 2706} |
| `playwrightServerPssKb` | {'int': 2706} |
| `playwrightWorkerPssKb` | {'int': 2706} |
| `sandHostPssKb` | {'int': 2706} |
| `sessionSyncPssKb` | {'int': 2706} |
| `storeFusePssKb` | {'int': 2706} |
| `supervisorPssKb` | {'int': 2706} |
| `systemdJournaldPssKb` | {'int': 2706} |
| `systemdOtherPssKb` | {'int': 2706} |
| `trustAnchorsPssKb` | {'int': 2706} |
| `uaGovernorPssKb` | {'int': 2706} |
| `unrecognizedNodeProcesses` | {'int': 2706} |
| `unrecognizedNodePssKb` | {'int': 2706} |
| `unrecognizedOtherPssKb` | {'int': 2706} |
| `webBotAuthPssKb` | {'int': 2706} |
| `websockifyPssKb` | {'int': 2706} |
| `windowRouterPssKb` | {'int': 2706} |
| `x11vncPssKb` | {'int': 2706} |
| `xfcePanelPssKb` | {'int': 2706} |
| `xfwm4PssKb` | {'int': 2706} |
| `xvfbPssKb` | {'int': 2706} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 542} |
| `kind` | {'str': 542} |
| `source` | {'str': 542} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2706 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
