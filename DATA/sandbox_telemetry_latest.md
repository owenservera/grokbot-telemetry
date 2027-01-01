# sandbox_telemetry_parse — 2027-01-02 00:36:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6947216 lines=9930
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4481 |
| `process_role_sample` | 4481 |
| `store_fuse_start` | 956 |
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
| `chromeBrowserPssKb` | {'int': 4481} |
| `chromeGpuPssKb` | {'int': 4481} |
| `chromeOtherPssKb` | {'int': 4481} |
| `chromeProcesses` | {'int': 4481} |
| `chromeProfiles` | {'int': 4481} |
| `chromeRendererMaxPssKb` | {'int': 4481} |
| `chromeRendererPssKb` | {'int': 4481} |
| `chromeRenderers` | {'int': 4481} |
| `chromeTabs` | {'int': 4481} |
| `chromeTabsProbedProfiles` | {'int': 4481} |
| `chromeUtilityPssKb` | {'int': 4481} |
| `desktopPssKb` | {'int': 4481} |
| `hostPssKb` | {'int': 4481} |
| `initMode` | {'str': 4481} |
| `kind` | {'str': 4481} |
| `memAvailableKb` | {'int': 4481} |
| `memTotalKb` | {'int': 4481} |
| `memoryTuning` | {'bool': 4481} |
| `otherPssKb` | {'int': 4481} |
| `processes` | {'int': 4481} |
| `pssFallbackProcesses` | {'int': 4481} |
| `pssShmemKb` | {'int': 4481} |
| `shmemKb` | {'int': 4481} |
| `systemdProcesses` | {'int': 4481} |
| `systemdPssKb` | {'int': 4481} |
| `tmpfsDevShmKb` | {'int': 4481} |
| `tmpfsOtherKb` | {'int': 4481} |
| `tmpfsRunKb` | {'int': 4481} |
| `tmpfsRunUserKb` | {'int': 4481} |
| `tmpfsTailnetKb` | {'int': 4481} |
| `tmpfsTotalUsedKb` | {'int': 4481} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4481} |
| `boundedLogPssKb` | {'int': 4481} |
| `boxNodeOtherPssKb` | {'int': 4481} |
| `boxSystemPssKb` | {'int': 4481} |
| `cookiePersistPssKb` | {'int': 4481} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4481} |
| `desktopOtherPssKb` | {'int': 4481} |
| `egressTunnelPssKb` | {'int': 4481} |
| `execDaemonPrimaryPssKb` | {'int': 4481} |
| `execDaemonWindowProcesses` | {'int': 4481} |
| `execDaemonWindowPssKb` | {'int': 4481} |
| `exitWatchPssKb` | {'int': 4481} |
| `kind` | {'str': 4481} |
| `memoryTuning` | {'bool': 4481} |
| `memoryWatchPssKb` | {'int': 4481} |
| `picomPssKb` | {'int': 4481} |
| `playwrightServerPssKb` | {'int': 4481} |
| `playwrightWorkerPssKb` | {'int': 4481} |
| `sandHostPssKb` | {'int': 4481} |
| `sessionSyncPssKb` | {'int': 4481} |
| `storeFusePssKb` | {'int': 4481} |
| `supervisorPssKb` | {'int': 4481} |
| `systemdJournaldPssKb` | {'int': 4481} |
| `systemdOtherPssKb` | {'int': 4481} |
| `trustAnchorsPssKb` | {'int': 4481} |
| `uaGovernorPssKb` | {'int': 4481} |
| `unrecognizedNodeProcesses` | {'int': 4481} |
| `unrecognizedNodePssKb` | {'int': 4481} |
| `unrecognizedOtherPssKb` | {'int': 4481} |
| `webBotAuthPssKb` | {'int': 4481} |
| `websockifyPssKb` | {'int': 4481} |
| `windowRouterPssKb` | {'int': 4481} |
| `x11vncPssKb` | {'int': 4481} |
| `xfcePanelPssKb` | {'int': 4481} |
| `xfwm4PssKb` | {'int': 4481} |
| `xvfbPssKb` | {'int': 4481} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 956} |
| `kind` | {'str': 956} |
| `source` | {'str': 956} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4481 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
