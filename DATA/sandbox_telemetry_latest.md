# sandbox_telemetry_parse — 2027-01-01 16:30:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6450499 lines=9213
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4161 |
| `process_role_sample` | 4161 |
| `store_fuse_start` | 879 |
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
| `chromeBrowserPssKb` | {'int': 4161} |
| `chromeGpuPssKb` | {'int': 4161} |
| `chromeOtherPssKb` | {'int': 4161} |
| `chromeProcesses` | {'int': 4161} |
| `chromeProfiles` | {'int': 4161} |
| `chromeRendererMaxPssKb` | {'int': 4161} |
| `chromeRendererPssKb` | {'int': 4161} |
| `chromeRenderers` | {'int': 4161} |
| `chromeTabs` | {'int': 4161} |
| `chromeTabsProbedProfiles` | {'int': 4161} |
| `chromeUtilityPssKb` | {'int': 4161} |
| `desktopPssKb` | {'int': 4161} |
| `hostPssKb` | {'int': 4161} |
| `initMode` | {'str': 4161} |
| `kind` | {'str': 4161} |
| `memAvailableKb` | {'int': 4161} |
| `memTotalKb` | {'int': 4161} |
| `memoryTuning` | {'bool': 4161} |
| `otherPssKb` | {'int': 4161} |
| `processes` | {'int': 4161} |
| `pssFallbackProcesses` | {'int': 4161} |
| `pssShmemKb` | {'int': 4161} |
| `shmemKb` | {'int': 4161} |
| `systemdProcesses` | {'int': 4161} |
| `systemdPssKb` | {'int': 4161} |
| `tmpfsDevShmKb` | {'int': 4161} |
| `tmpfsOtherKb` | {'int': 4161} |
| `tmpfsRunKb` | {'int': 4161} |
| `tmpfsRunUserKb` | {'int': 4161} |
| `tmpfsTailnetKb` | {'int': 4161} |
| `tmpfsTotalUsedKb` | {'int': 4161} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4161} |
| `boundedLogPssKb` | {'int': 4161} |
| `boxNodeOtherPssKb` | {'int': 4161} |
| `boxSystemPssKb` | {'int': 4161} |
| `cookiePersistPssKb` | {'int': 4161} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4161} |
| `desktopOtherPssKb` | {'int': 4161} |
| `egressTunnelPssKb` | {'int': 4161} |
| `execDaemonPrimaryPssKb` | {'int': 4161} |
| `execDaemonWindowProcesses` | {'int': 4161} |
| `execDaemonWindowPssKb` | {'int': 4161} |
| `exitWatchPssKb` | {'int': 4161} |
| `kind` | {'str': 4161} |
| `memoryTuning` | {'bool': 4161} |
| `memoryWatchPssKb` | {'int': 4161} |
| `picomPssKb` | {'int': 4161} |
| `playwrightServerPssKb` | {'int': 4161} |
| `playwrightWorkerPssKb` | {'int': 4161} |
| `sandHostPssKb` | {'int': 4161} |
| `sessionSyncPssKb` | {'int': 4161} |
| `storeFusePssKb` | {'int': 4161} |
| `supervisorPssKb` | {'int': 4161} |
| `systemdJournaldPssKb` | {'int': 4161} |
| `systemdOtherPssKb` | {'int': 4161} |
| `trustAnchorsPssKb` | {'int': 4161} |
| `uaGovernorPssKb` | {'int': 4161} |
| `unrecognizedNodeProcesses` | {'int': 4161} |
| `unrecognizedNodePssKb` | {'int': 4161} |
| `unrecognizedOtherPssKb` | {'int': 4161} |
| `webBotAuthPssKb` | {'int': 4161} |
| `websockifyPssKb` | {'int': 4161} |
| `windowRouterPssKb` | {'int': 4161} |
| `x11vncPssKb` | {'int': 4161} |
| `xfcePanelPssKb` | {'int': 4161} |
| `xfwm4PssKb` | {'int': 4161} |
| `xvfbPssKb` | {'int': 4161} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 879} |
| `kind` | {'str': 879} |
| `source` | {'str': 879} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4161 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
