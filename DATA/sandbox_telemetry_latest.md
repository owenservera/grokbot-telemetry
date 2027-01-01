# sandbox_telemetry_parse — 2027-01-01 06:07:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5774357 lines=8244
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3725 |
| `process_role_sample` | 3725 |
| `store_fuse_start` | 782 |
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
| `chromeBrowserPssKb` | {'int': 3725} |
| `chromeGpuPssKb` | {'int': 3725} |
| `chromeOtherPssKb` | {'int': 3725} |
| `chromeProcesses` | {'int': 3725} |
| `chromeProfiles` | {'int': 3725} |
| `chromeRendererMaxPssKb` | {'int': 3725} |
| `chromeRendererPssKb` | {'int': 3725} |
| `chromeRenderers` | {'int': 3725} |
| `chromeTabs` | {'int': 3725} |
| `chromeTabsProbedProfiles` | {'int': 3725} |
| `chromeUtilityPssKb` | {'int': 3725} |
| `desktopPssKb` | {'int': 3725} |
| `hostPssKb` | {'int': 3725} |
| `initMode` | {'str': 3725} |
| `kind` | {'str': 3725} |
| `memAvailableKb` | {'int': 3725} |
| `memTotalKb` | {'int': 3725} |
| `memoryTuning` | {'bool': 3725} |
| `otherPssKb` | {'int': 3725} |
| `processes` | {'int': 3725} |
| `pssFallbackProcesses` | {'int': 3725} |
| `pssShmemKb` | {'int': 3725} |
| `shmemKb` | {'int': 3725} |
| `systemdProcesses` | {'int': 3725} |
| `systemdPssKb` | {'int': 3725} |
| `tmpfsDevShmKb` | {'int': 3725} |
| `tmpfsOtherKb` | {'int': 3725} |
| `tmpfsRunKb` | {'int': 3725} |
| `tmpfsRunUserKb` | {'int': 3725} |
| `tmpfsTailnetKb` | {'int': 3725} |
| `tmpfsTotalUsedKb` | {'int': 3725} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3725} |
| `boundedLogPssKb` | {'int': 3725} |
| `boxNodeOtherPssKb` | {'int': 3725} |
| `boxSystemPssKb` | {'int': 3725} |
| `cookiePersistPssKb` | {'int': 3725} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3725} |
| `desktopOtherPssKb` | {'int': 3725} |
| `egressTunnelPssKb` | {'int': 3725} |
| `execDaemonPrimaryPssKb` | {'int': 3725} |
| `execDaemonWindowProcesses` | {'int': 3725} |
| `execDaemonWindowPssKb` | {'int': 3725} |
| `exitWatchPssKb` | {'int': 3725} |
| `kind` | {'str': 3725} |
| `memoryTuning` | {'bool': 3725} |
| `memoryWatchPssKb` | {'int': 3725} |
| `picomPssKb` | {'int': 3725} |
| `playwrightServerPssKb` | {'int': 3725} |
| `playwrightWorkerPssKb` | {'int': 3725} |
| `sandHostPssKb` | {'int': 3725} |
| `sessionSyncPssKb` | {'int': 3725} |
| `storeFusePssKb` | {'int': 3725} |
| `supervisorPssKb` | {'int': 3725} |
| `systemdJournaldPssKb` | {'int': 3725} |
| `systemdOtherPssKb` | {'int': 3725} |
| `trustAnchorsPssKb` | {'int': 3725} |
| `uaGovernorPssKb` | {'int': 3725} |
| `unrecognizedNodeProcesses` | {'int': 3725} |
| `unrecognizedNodePssKb` | {'int': 3725} |
| `unrecognizedOtherPssKb` | {'int': 3725} |
| `webBotAuthPssKb` | {'int': 3725} |
| `websockifyPssKb` | {'int': 3725} |
| `windowRouterPssKb` | {'int': 3725} |
| `x11vncPssKb` | {'int': 3725} |
| `xfcePanelPssKb` | {'int': 3725} |
| `xfwm4PssKb` | {'int': 3725} |
| `xvfbPssKb` | {'int': 3725} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 782} |
| `kind` | {'str': 782} |
| `source` | {'str': 782} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3725 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
