# sandbox_telemetry_parse — 2027-01-01 07:13:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5851907 lines=8355
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3775 |
| `process_role_sample` | 3775 |
| `store_fuse_start` | 793 |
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
| `chromeBrowserPssKb` | {'int': 3775} |
| `chromeGpuPssKb` | {'int': 3775} |
| `chromeOtherPssKb` | {'int': 3775} |
| `chromeProcesses` | {'int': 3775} |
| `chromeProfiles` | {'int': 3775} |
| `chromeRendererMaxPssKb` | {'int': 3775} |
| `chromeRendererPssKb` | {'int': 3775} |
| `chromeRenderers` | {'int': 3775} |
| `chromeTabs` | {'int': 3775} |
| `chromeTabsProbedProfiles` | {'int': 3775} |
| `chromeUtilityPssKb` | {'int': 3775} |
| `desktopPssKb` | {'int': 3775} |
| `hostPssKb` | {'int': 3775} |
| `initMode` | {'str': 3775} |
| `kind` | {'str': 3775} |
| `memAvailableKb` | {'int': 3775} |
| `memTotalKb` | {'int': 3775} |
| `memoryTuning` | {'bool': 3775} |
| `otherPssKb` | {'int': 3775} |
| `processes` | {'int': 3775} |
| `pssFallbackProcesses` | {'int': 3775} |
| `pssShmemKb` | {'int': 3775} |
| `shmemKb` | {'int': 3775} |
| `systemdProcesses` | {'int': 3775} |
| `systemdPssKb` | {'int': 3775} |
| `tmpfsDevShmKb` | {'int': 3775} |
| `tmpfsOtherKb` | {'int': 3775} |
| `tmpfsRunKb` | {'int': 3775} |
| `tmpfsRunUserKb` | {'int': 3775} |
| `tmpfsTailnetKb` | {'int': 3775} |
| `tmpfsTotalUsedKb` | {'int': 3775} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3775} |
| `boundedLogPssKb` | {'int': 3775} |
| `boxNodeOtherPssKb` | {'int': 3775} |
| `boxSystemPssKb` | {'int': 3775} |
| `cookiePersistPssKb` | {'int': 3775} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3775} |
| `desktopOtherPssKb` | {'int': 3775} |
| `egressTunnelPssKb` | {'int': 3775} |
| `execDaemonPrimaryPssKb` | {'int': 3775} |
| `execDaemonWindowProcesses` | {'int': 3775} |
| `execDaemonWindowPssKb` | {'int': 3775} |
| `exitWatchPssKb` | {'int': 3775} |
| `kind` | {'str': 3775} |
| `memoryTuning` | {'bool': 3775} |
| `memoryWatchPssKb` | {'int': 3775} |
| `picomPssKb` | {'int': 3775} |
| `playwrightServerPssKb` | {'int': 3775} |
| `playwrightWorkerPssKb` | {'int': 3775} |
| `sandHostPssKb` | {'int': 3775} |
| `sessionSyncPssKb` | {'int': 3775} |
| `storeFusePssKb` | {'int': 3775} |
| `supervisorPssKb` | {'int': 3775} |
| `systemdJournaldPssKb` | {'int': 3775} |
| `systemdOtherPssKb` | {'int': 3775} |
| `trustAnchorsPssKb` | {'int': 3775} |
| `uaGovernorPssKb` | {'int': 3775} |
| `unrecognizedNodeProcesses` | {'int': 3775} |
| `unrecognizedNodePssKb` | {'int': 3775} |
| `unrecognizedOtherPssKb` | {'int': 3775} |
| `webBotAuthPssKb` | {'int': 3775} |
| `websockifyPssKb` | {'int': 3775} |
| `windowRouterPssKb` | {'int': 3775} |
| `x11vncPssKb` | {'int': 3775} |
| `xfcePanelPssKb` | {'int': 3775} |
| `xfwm4PssKb` | {'int': 3775} |
| `xvfbPssKb` | {'int': 3775} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 793} |
| `kind` | {'str': 793} |
| `source` | {'str': 793} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3775 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
