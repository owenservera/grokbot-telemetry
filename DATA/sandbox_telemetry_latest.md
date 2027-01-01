# sandbox_telemetry_parse — 2027-01-01 23:10:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6858857 lines=9804
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4424 |
| `process_role_sample` | 4424 |
| `store_fuse_start` | 944 |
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
| `chromeBrowserPssKb` | {'int': 4424} |
| `chromeGpuPssKb` | {'int': 4424} |
| `chromeOtherPssKb` | {'int': 4424} |
| `chromeProcesses` | {'int': 4424} |
| `chromeProfiles` | {'int': 4424} |
| `chromeRendererMaxPssKb` | {'int': 4424} |
| `chromeRendererPssKb` | {'int': 4424} |
| `chromeRenderers` | {'int': 4424} |
| `chromeTabs` | {'int': 4424} |
| `chromeTabsProbedProfiles` | {'int': 4424} |
| `chromeUtilityPssKb` | {'int': 4424} |
| `desktopPssKb` | {'int': 4424} |
| `hostPssKb` | {'int': 4424} |
| `initMode` | {'str': 4424} |
| `kind` | {'str': 4424} |
| `memAvailableKb` | {'int': 4424} |
| `memTotalKb` | {'int': 4424} |
| `memoryTuning` | {'bool': 4424} |
| `otherPssKb` | {'int': 4424} |
| `processes` | {'int': 4424} |
| `pssFallbackProcesses` | {'int': 4424} |
| `pssShmemKb` | {'int': 4424} |
| `shmemKb` | {'int': 4424} |
| `systemdProcesses` | {'int': 4424} |
| `systemdPssKb` | {'int': 4424} |
| `tmpfsDevShmKb` | {'int': 4424} |
| `tmpfsOtherKb` | {'int': 4424} |
| `tmpfsRunKb` | {'int': 4424} |
| `tmpfsRunUserKb` | {'int': 4424} |
| `tmpfsTailnetKb` | {'int': 4424} |
| `tmpfsTotalUsedKb` | {'int': 4424} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4424} |
| `boundedLogPssKb` | {'int': 4424} |
| `boxNodeOtherPssKb` | {'int': 4424} |
| `boxSystemPssKb` | {'int': 4424} |
| `cookiePersistPssKb` | {'int': 4424} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4424} |
| `desktopOtherPssKb` | {'int': 4424} |
| `egressTunnelPssKb` | {'int': 4424} |
| `execDaemonPrimaryPssKb` | {'int': 4424} |
| `execDaemonWindowProcesses` | {'int': 4424} |
| `execDaemonWindowPssKb` | {'int': 4424} |
| `exitWatchPssKb` | {'int': 4424} |
| `kind` | {'str': 4424} |
| `memoryTuning` | {'bool': 4424} |
| `memoryWatchPssKb` | {'int': 4424} |
| `picomPssKb` | {'int': 4424} |
| `playwrightServerPssKb` | {'int': 4424} |
| `playwrightWorkerPssKb` | {'int': 4424} |
| `sandHostPssKb` | {'int': 4424} |
| `sessionSyncPssKb` | {'int': 4424} |
| `storeFusePssKb` | {'int': 4424} |
| `supervisorPssKb` | {'int': 4424} |
| `systemdJournaldPssKb` | {'int': 4424} |
| `systemdOtherPssKb` | {'int': 4424} |
| `trustAnchorsPssKb` | {'int': 4424} |
| `uaGovernorPssKb` | {'int': 4424} |
| `unrecognizedNodeProcesses` | {'int': 4424} |
| `unrecognizedNodePssKb` | {'int': 4424} |
| `unrecognizedOtherPssKb` | {'int': 4424} |
| `webBotAuthPssKb` | {'int': 4424} |
| `websockifyPssKb` | {'int': 4424} |
| `windowRouterPssKb` | {'int': 4424} |
| `x11vncPssKb` | {'int': 4424} |
| `xfcePanelPssKb` | {'int': 4424} |
| `xfwm4PssKb` | {'int': 4424} |
| `xvfbPssKb` | {'int': 4424} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 944} |
| `kind` | {'str': 944} |
| `source` | {'str': 944} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4424 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
