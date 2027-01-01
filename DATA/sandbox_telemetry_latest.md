# sandbox_telemetry_parse — 2027-01-01 06:48:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5816442 lines=8307
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3752 |
| `process_role_sample` | 3752 |
| `store_fuse_start` | 791 |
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
| `chromeBrowserPssKb` | {'int': 3752} |
| `chromeGpuPssKb` | {'int': 3752} |
| `chromeOtherPssKb` | {'int': 3752} |
| `chromeProcesses` | {'int': 3752} |
| `chromeProfiles` | {'int': 3752} |
| `chromeRendererMaxPssKb` | {'int': 3752} |
| `chromeRendererPssKb` | {'int': 3752} |
| `chromeRenderers` | {'int': 3752} |
| `chromeTabs` | {'int': 3752} |
| `chromeTabsProbedProfiles` | {'int': 3752} |
| `chromeUtilityPssKb` | {'int': 3752} |
| `desktopPssKb` | {'int': 3752} |
| `hostPssKb` | {'int': 3752} |
| `initMode` | {'str': 3752} |
| `kind` | {'str': 3752} |
| `memAvailableKb` | {'int': 3752} |
| `memTotalKb` | {'int': 3752} |
| `memoryTuning` | {'bool': 3752} |
| `otherPssKb` | {'int': 3752} |
| `processes` | {'int': 3752} |
| `pssFallbackProcesses` | {'int': 3752} |
| `pssShmemKb` | {'int': 3752} |
| `shmemKb` | {'int': 3752} |
| `systemdProcesses` | {'int': 3752} |
| `systemdPssKb` | {'int': 3752} |
| `tmpfsDevShmKb` | {'int': 3752} |
| `tmpfsOtherKb` | {'int': 3752} |
| `tmpfsRunKb` | {'int': 3752} |
| `tmpfsRunUserKb` | {'int': 3752} |
| `tmpfsTailnetKb` | {'int': 3752} |
| `tmpfsTotalUsedKb` | {'int': 3752} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3752} |
| `boundedLogPssKb` | {'int': 3752} |
| `boxNodeOtherPssKb` | {'int': 3752} |
| `boxSystemPssKb` | {'int': 3752} |
| `cookiePersistPssKb` | {'int': 3752} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3752} |
| `desktopOtherPssKb` | {'int': 3752} |
| `egressTunnelPssKb` | {'int': 3752} |
| `execDaemonPrimaryPssKb` | {'int': 3752} |
| `execDaemonWindowProcesses` | {'int': 3752} |
| `execDaemonWindowPssKb` | {'int': 3752} |
| `exitWatchPssKb` | {'int': 3752} |
| `kind` | {'str': 3752} |
| `memoryTuning` | {'bool': 3752} |
| `memoryWatchPssKb` | {'int': 3752} |
| `picomPssKb` | {'int': 3752} |
| `playwrightServerPssKb` | {'int': 3752} |
| `playwrightWorkerPssKb` | {'int': 3752} |
| `sandHostPssKb` | {'int': 3752} |
| `sessionSyncPssKb` | {'int': 3752} |
| `storeFusePssKb` | {'int': 3752} |
| `supervisorPssKb` | {'int': 3752} |
| `systemdJournaldPssKb` | {'int': 3752} |
| `systemdOtherPssKb` | {'int': 3752} |
| `trustAnchorsPssKb` | {'int': 3752} |
| `uaGovernorPssKb` | {'int': 3752} |
| `unrecognizedNodeProcesses` | {'int': 3752} |
| `unrecognizedNodePssKb` | {'int': 3752} |
| `unrecognizedOtherPssKb` | {'int': 3752} |
| `webBotAuthPssKb` | {'int': 3752} |
| `websockifyPssKb` | {'int': 3752} |
| `windowRouterPssKb` | {'int': 3752} |
| `x11vncPssKb` | {'int': 3752} |
| `xfcePanelPssKb` | {'int': 3752} |
| `xfwm4PssKb` | {'int': 3752} |
| `xvfbPssKb` | {'int': 3752} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 791} |
| `kind` | {'str': 791} |
| `source` | {'str': 791} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3752 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
