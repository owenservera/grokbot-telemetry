# sandbox_telemetry_parse — 2027-01-01 12:44:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6193582 lines=8851
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3995 |
| `process_role_sample` | 3995 |
| `store_fuse_start` | 849 |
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
| `chromeBrowserPssKb` | {'int': 3995} |
| `chromeGpuPssKb` | {'int': 3995} |
| `chromeOtherPssKb` | {'int': 3995} |
| `chromeProcesses` | {'int': 3995} |
| `chromeProfiles` | {'int': 3995} |
| `chromeRendererMaxPssKb` | {'int': 3995} |
| `chromeRendererPssKb` | {'int': 3995} |
| `chromeRenderers` | {'int': 3995} |
| `chromeTabs` | {'int': 3995} |
| `chromeTabsProbedProfiles` | {'int': 3995} |
| `chromeUtilityPssKb` | {'int': 3995} |
| `desktopPssKb` | {'int': 3995} |
| `hostPssKb` | {'int': 3995} |
| `initMode` | {'str': 3995} |
| `kind` | {'str': 3995} |
| `memAvailableKb` | {'int': 3995} |
| `memTotalKb` | {'int': 3995} |
| `memoryTuning` | {'bool': 3995} |
| `otherPssKb` | {'int': 3995} |
| `processes` | {'int': 3995} |
| `pssFallbackProcesses` | {'int': 3995} |
| `pssShmemKb` | {'int': 3995} |
| `shmemKb` | {'int': 3995} |
| `systemdProcesses` | {'int': 3995} |
| `systemdPssKb` | {'int': 3995} |
| `tmpfsDevShmKb` | {'int': 3995} |
| `tmpfsOtherKb` | {'int': 3995} |
| `tmpfsRunKb` | {'int': 3995} |
| `tmpfsRunUserKb` | {'int': 3995} |
| `tmpfsTailnetKb` | {'int': 3995} |
| `tmpfsTotalUsedKb` | {'int': 3995} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3995} |
| `boundedLogPssKb` | {'int': 3995} |
| `boxNodeOtherPssKb` | {'int': 3995} |
| `boxSystemPssKb` | {'int': 3995} |
| `cookiePersistPssKb` | {'int': 3995} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3995} |
| `desktopOtherPssKb` | {'int': 3995} |
| `egressTunnelPssKb` | {'int': 3995} |
| `execDaemonPrimaryPssKb` | {'int': 3995} |
| `execDaemonWindowProcesses` | {'int': 3995} |
| `execDaemonWindowPssKb` | {'int': 3995} |
| `exitWatchPssKb` | {'int': 3995} |
| `kind` | {'str': 3995} |
| `memoryTuning` | {'bool': 3995} |
| `memoryWatchPssKb` | {'int': 3995} |
| `picomPssKb` | {'int': 3995} |
| `playwrightServerPssKb` | {'int': 3995} |
| `playwrightWorkerPssKb` | {'int': 3995} |
| `sandHostPssKb` | {'int': 3995} |
| `sessionSyncPssKb` | {'int': 3995} |
| `storeFusePssKb` | {'int': 3995} |
| `supervisorPssKb` | {'int': 3995} |
| `systemdJournaldPssKb` | {'int': 3995} |
| `systemdOtherPssKb` | {'int': 3995} |
| `trustAnchorsPssKb` | {'int': 3995} |
| `uaGovernorPssKb` | {'int': 3995} |
| `unrecognizedNodeProcesses` | {'int': 3995} |
| `unrecognizedNodePssKb` | {'int': 3995} |
| `unrecognizedOtherPssKb` | {'int': 3995} |
| `webBotAuthPssKb` | {'int': 3995} |
| `websockifyPssKb` | {'int': 3995} |
| `windowRouterPssKb` | {'int': 3995} |
| `x11vncPssKb` | {'int': 3995} |
| `xfcePanelPssKb` | {'int': 3995} |
| `xfwm4PssKb` | {'int': 3995} |
| `xvfbPssKb` | {'int': 3995} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 849} |
| `kind` | {'str': 849} |
| `source` | {'str': 849} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3995 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
