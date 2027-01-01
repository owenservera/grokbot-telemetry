# sandbox_telemetry_parse — 2027-01-01 02:54:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5563305 lines=7940
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3589 |
| `process_role_sample` | 3589 |
| `store_fuse_start` | 750 |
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
| `chromeBrowserPssKb` | {'int': 3589} |
| `chromeGpuPssKb` | {'int': 3589} |
| `chromeOtherPssKb` | {'int': 3589} |
| `chromeProcesses` | {'int': 3589} |
| `chromeProfiles` | {'int': 3589} |
| `chromeRendererMaxPssKb` | {'int': 3589} |
| `chromeRendererPssKb` | {'int': 3589} |
| `chromeRenderers` | {'int': 3589} |
| `chromeTabs` | {'int': 3589} |
| `chromeTabsProbedProfiles` | {'int': 3589} |
| `chromeUtilityPssKb` | {'int': 3589} |
| `desktopPssKb` | {'int': 3589} |
| `hostPssKb` | {'int': 3589} |
| `initMode` | {'str': 3589} |
| `kind` | {'str': 3589} |
| `memAvailableKb` | {'int': 3589} |
| `memTotalKb` | {'int': 3589} |
| `memoryTuning` | {'bool': 3589} |
| `otherPssKb` | {'int': 3589} |
| `processes` | {'int': 3589} |
| `pssFallbackProcesses` | {'int': 3589} |
| `pssShmemKb` | {'int': 3589} |
| `shmemKb` | {'int': 3589} |
| `systemdProcesses` | {'int': 3589} |
| `systemdPssKb` | {'int': 3589} |
| `tmpfsDevShmKb` | {'int': 3589} |
| `tmpfsOtherKb` | {'int': 3589} |
| `tmpfsRunKb` | {'int': 3589} |
| `tmpfsRunUserKb` | {'int': 3589} |
| `tmpfsTailnetKb` | {'int': 3589} |
| `tmpfsTotalUsedKb` | {'int': 3589} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3589} |
| `boundedLogPssKb` | {'int': 3589} |
| `boxNodeOtherPssKb` | {'int': 3589} |
| `boxSystemPssKb` | {'int': 3589} |
| `cookiePersistPssKb` | {'int': 3589} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3589} |
| `desktopOtherPssKb` | {'int': 3589} |
| `egressTunnelPssKb` | {'int': 3589} |
| `execDaemonPrimaryPssKb` | {'int': 3589} |
| `execDaemonWindowProcesses` | {'int': 3589} |
| `execDaemonWindowPssKb` | {'int': 3589} |
| `exitWatchPssKb` | {'int': 3589} |
| `kind` | {'str': 3589} |
| `memoryTuning` | {'bool': 3589} |
| `memoryWatchPssKb` | {'int': 3589} |
| `picomPssKb` | {'int': 3589} |
| `playwrightServerPssKb` | {'int': 3589} |
| `playwrightWorkerPssKb` | {'int': 3589} |
| `sandHostPssKb` | {'int': 3589} |
| `sessionSyncPssKb` | {'int': 3589} |
| `storeFusePssKb` | {'int': 3589} |
| `supervisorPssKb` | {'int': 3589} |
| `systemdJournaldPssKb` | {'int': 3589} |
| `systemdOtherPssKb` | {'int': 3589} |
| `trustAnchorsPssKb` | {'int': 3589} |
| `uaGovernorPssKb` | {'int': 3589} |
| `unrecognizedNodeProcesses` | {'int': 3589} |
| `unrecognizedNodePssKb` | {'int': 3589} |
| `unrecognizedOtherPssKb` | {'int': 3589} |
| `webBotAuthPssKb` | {'int': 3589} |
| `websockifyPssKb` | {'int': 3589} |
| `windowRouterPssKb` | {'int': 3589} |
| `x11vncPssKb` | {'int': 3589} |
| `xfcePanelPssKb` | {'int': 3589} |
| `xfwm4PssKb` | {'int': 3589} |
| `xvfbPssKb` | {'int': 3589} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 750} |
| `kind` | {'str': 750} |
| `source` | {'str': 750} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3589 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
