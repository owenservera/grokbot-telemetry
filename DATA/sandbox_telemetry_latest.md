# sandbox_telemetry_parse — 2027-01-02 02:55:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7114257 lines=10164
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4589 |
| `process_role_sample` | 4589 |
| `store_fuse_start` | 974 |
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
| `chromeBrowserPssKb` | {'int': 4589} |
| `chromeGpuPssKb` | {'int': 4589} |
| `chromeOtherPssKb` | {'int': 4589} |
| `chromeProcesses` | {'int': 4589} |
| `chromeProfiles` | {'int': 4589} |
| `chromeRendererMaxPssKb` | {'int': 4589} |
| `chromeRendererPssKb` | {'int': 4589} |
| `chromeRenderers` | {'int': 4589} |
| `chromeTabs` | {'int': 4589} |
| `chromeTabsProbedProfiles` | {'int': 4589} |
| `chromeUtilityPssKb` | {'int': 4589} |
| `desktopPssKb` | {'int': 4589} |
| `hostPssKb` | {'int': 4589} |
| `initMode` | {'str': 4589} |
| `kind` | {'str': 4589} |
| `memAvailableKb` | {'int': 4589} |
| `memTotalKb` | {'int': 4589} |
| `memoryTuning` | {'bool': 4589} |
| `otherPssKb` | {'int': 4589} |
| `processes` | {'int': 4589} |
| `pssFallbackProcesses` | {'int': 4589} |
| `pssShmemKb` | {'int': 4589} |
| `shmemKb` | {'int': 4589} |
| `systemdProcesses` | {'int': 4589} |
| `systemdPssKb` | {'int': 4589} |
| `tmpfsDevShmKb` | {'int': 4589} |
| `tmpfsOtherKb` | {'int': 4589} |
| `tmpfsRunKb` | {'int': 4589} |
| `tmpfsRunUserKb` | {'int': 4589} |
| `tmpfsTailnetKb` | {'int': 4589} |
| `tmpfsTotalUsedKb` | {'int': 4589} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4589} |
| `boundedLogPssKb` | {'int': 4589} |
| `boxNodeOtherPssKb` | {'int': 4589} |
| `boxSystemPssKb` | {'int': 4589} |
| `cookiePersistPssKb` | {'int': 4589} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4589} |
| `desktopOtherPssKb` | {'int': 4589} |
| `egressTunnelPssKb` | {'int': 4589} |
| `execDaemonPrimaryPssKb` | {'int': 4589} |
| `execDaemonWindowProcesses` | {'int': 4589} |
| `execDaemonWindowPssKb` | {'int': 4589} |
| `exitWatchPssKb` | {'int': 4589} |
| `kind` | {'str': 4589} |
| `memoryTuning` | {'bool': 4589} |
| `memoryWatchPssKb` | {'int': 4589} |
| `picomPssKb` | {'int': 4589} |
| `playwrightServerPssKb` | {'int': 4589} |
| `playwrightWorkerPssKb` | {'int': 4589} |
| `sandHostPssKb` | {'int': 4589} |
| `sessionSyncPssKb` | {'int': 4589} |
| `storeFusePssKb` | {'int': 4589} |
| `supervisorPssKb` | {'int': 4589} |
| `systemdJournaldPssKb` | {'int': 4589} |
| `systemdOtherPssKb` | {'int': 4589} |
| `trustAnchorsPssKb` | {'int': 4589} |
| `uaGovernorPssKb` | {'int': 4589} |
| `unrecognizedNodeProcesses` | {'int': 4589} |
| `unrecognizedNodePssKb` | {'int': 4589} |
| `unrecognizedOtherPssKb` | {'int': 4589} |
| `webBotAuthPssKb` | {'int': 4589} |
| `websockifyPssKb` | {'int': 4589} |
| `windowRouterPssKb` | {'int': 4589} |
| `x11vncPssKb` | {'int': 4589} |
| `xfcePanelPssKb` | {'int': 4589} |
| `xfwm4PssKb` | {'int': 4589} |
| `xvfbPssKb` | {'int': 4589} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 974} |
| `kind` | {'str': 974} |
| `source` | {'str': 974} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4589 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
