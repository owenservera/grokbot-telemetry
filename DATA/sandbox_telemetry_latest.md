# sandbox_telemetry_parse — 2027-01-02 14:25:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7852617 lines=11222
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5065 |
| `process_role_sample` | 5065 |
| `store_fuse_start` | 1080 |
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
| `chromeBrowserPssKb` | {'int': 5065} |
| `chromeGpuPssKb` | {'int': 5065} |
| `chromeOtherPssKb` | {'int': 5065} |
| `chromeProcesses` | {'int': 5065} |
| `chromeProfiles` | {'int': 5065} |
| `chromeRendererMaxPssKb` | {'int': 5065} |
| `chromeRendererPssKb` | {'int': 5065} |
| `chromeRenderers` | {'int': 5065} |
| `chromeTabs` | {'int': 5065} |
| `chromeTabsProbedProfiles` | {'int': 5065} |
| `chromeUtilityPssKb` | {'int': 5065} |
| `desktopPssKb` | {'int': 5065} |
| `hostPssKb` | {'int': 5065} |
| `initMode` | {'str': 5065} |
| `kind` | {'str': 5065} |
| `memAvailableKb` | {'int': 5065} |
| `memTotalKb` | {'int': 5065} |
| `memoryTuning` | {'bool': 5065} |
| `otherPssKb` | {'int': 5065} |
| `processes` | {'int': 5065} |
| `pssFallbackProcesses` | {'int': 5065} |
| `pssShmemKb` | {'int': 5065} |
| `shmemKb` | {'int': 5065} |
| `systemdProcesses` | {'int': 5065} |
| `systemdPssKb` | {'int': 5065} |
| `tmpfsDevShmKb` | {'int': 5065} |
| `tmpfsOtherKb` | {'int': 5065} |
| `tmpfsRunKb` | {'int': 5065} |
| `tmpfsRunUserKb` | {'int': 5065} |
| `tmpfsTailnetKb` | {'int': 5065} |
| `tmpfsTotalUsedKb` | {'int': 5065} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5065} |
| `boundedLogPssKb` | {'int': 5065} |
| `boxNodeOtherPssKb` | {'int': 5065} |
| `boxSystemPssKb` | {'int': 5065} |
| `cookiePersistPssKb` | {'int': 5065} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5065} |
| `desktopOtherPssKb` | {'int': 5065} |
| `egressTunnelPssKb` | {'int': 5065} |
| `execDaemonPrimaryPssKb` | {'int': 5065} |
| `execDaemonWindowProcesses` | {'int': 5065} |
| `execDaemonWindowPssKb` | {'int': 5065} |
| `exitWatchPssKb` | {'int': 5065} |
| `kind` | {'str': 5065} |
| `memoryTuning` | {'bool': 5065} |
| `memoryWatchPssKb` | {'int': 5065} |
| `picomPssKb` | {'int': 5065} |
| `playwrightServerPssKb` | {'int': 5065} |
| `playwrightWorkerPssKb` | {'int': 5065} |
| `sandHostPssKb` | {'int': 5065} |
| `sessionSyncPssKb` | {'int': 5065} |
| `storeFusePssKb` | {'int': 5065} |
| `supervisorPssKb` | {'int': 5065} |
| `systemdJournaldPssKb` | {'int': 5065} |
| `systemdOtherPssKb` | {'int': 5065} |
| `trustAnchorsPssKb` | {'int': 5065} |
| `uaGovernorPssKb` | {'int': 5065} |
| `unrecognizedNodeProcesses` | {'int': 5065} |
| `unrecognizedNodePssKb` | {'int': 5065} |
| `unrecognizedOtherPssKb` | {'int': 5065} |
| `webBotAuthPssKb` | {'int': 5065} |
| `websockifyPssKb` | {'int': 5065} |
| `windowRouterPssKb` | {'int': 5065} |
| `x11vncPssKb` | {'int': 5065} |
| `xfcePanelPssKb` | {'int': 5065} |
| `xfwm4PssKb` | {'int': 5065} |
| `xvfbPssKb` | {'int': 5065} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1080} |
| `kind` | {'str': 1080} |
| `source` | {'str': 1080} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5065 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
