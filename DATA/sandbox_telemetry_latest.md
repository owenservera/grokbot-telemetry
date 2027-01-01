# sandbox_telemetry_parse — 2027-01-01 10:28:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6059798 lines=8654
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3909 |
| `process_role_sample` | 3909 |
| `store_fuse_start` | 824 |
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
| `chromeBrowserPssKb` | {'int': 3909} |
| `chromeGpuPssKb` | {'int': 3909} |
| `chromeOtherPssKb` | {'int': 3909} |
| `chromeProcesses` | {'int': 3909} |
| `chromeProfiles` | {'int': 3909} |
| `chromeRendererMaxPssKb` | {'int': 3909} |
| `chromeRendererPssKb` | {'int': 3909} |
| `chromeRenderers` | {'int': 3909} |
| `chromeTabs` | {'int': 3909} |
| `chromeTabsProbedProfiles` | {'int': 3909} |
| `chromeUtilityPssKb` | {'int': 3909} |
| `desktopPssKb` | {'int': 3909} |
| `hostPssKb` | {'int': 3909} |
| `initMode` | {'str': 3909} |
| `kind` | {'str': 3909} |
| `memAvailableKb` | {'int': 3909} |
| `memTotalKb` | {'int': 3909} |
| `memoryTuning` | {'bool': 3909} |
| `otherPssKb` | {'int': 3909} |
| `processes` | {'int': 3909} |
| `pssFallbackProcesses` | {'int': 3909} |
| `pssShmemKb` | {'int': 3909} |
| `shmemKb` | {'int': 3909} |
| `systemdProcesses` | {'int': 3909} |
| `systemdPssKb` | {'int': 3909} |
| `tmpfsDevShmKb` | {'int': 3909} |
| `tmpfsOtherKb` | {'int': 3909} |
| `tmpfsRunKb` | {'int': 3909} |
| `tmpfsRunUserKb` | {'int': 3909} |
| `tmpfsTailnetKb` | {'int': 3909} |
| `tmpfsTotalUsedKb` | {'int': 3909} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3909} |
| `boundedLogPssKb` | {'int': 3909} |
| `boxNodeOtherPssKb` | {'int': 3909} |
| `boxSystemPssKb` | {'int': 3909} |
| `cookiePersistPssKb` | {'int': 3909} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3909} |
| `desktopOtherPssKb` | {'int': 3909} |
| `egressTunnelPssKb` | {'int': 3909} |
| `execDaemonPrimaryPssKb` | {'int': 3909} |
| `execDaemonWindowProcesses` | {'int': 3909} |
| `execDaemonWindowPssKb` | {'int': 3909} |
| `exitWatchPssKb` | {'int': 3909} |
| `kind` | {'str': 3909} |
| `memoryTuning` | {'bool': 3909} |
| `memoryWatchPssKb` | {'int': 3909} |
| `picomPssKb` | {'int': 3909} |
| `playwrightServerPssKb` | {'int': 3909} |
| `playwrightWorkerPssKb` | {'int': 3909} |
| `sandHostPssKb` | {'int': 3909} |
| `sessionSyncPssKb` | {'int': 3909} |
| `storeFusePssKb` | {'int': 3909} |
| `supervisorPssKb` | {'int': 3909} |
| `systemdJournaldPssKb` | {'int': 3909} |
| `systemdOtherPssKb` | {'int': 3909} |
| `trustAnchorsPssKb` | {'int': 3909} |
| `uaGovernorPssKb` | {'int': 3909} |
| `unrecognizedNodeProcesses` | {'int': 3909} |
| `unrecognizedNodePssKb` | {'int': 3909} |
| `unrecognizedOtherPssKb` | {'int': 3909} |
| `webBotAuthPssKb` | {'int': 3909} |
| `websockifyPssKb` | {'int': 3909} |
| `windowRouterPssKb` | {'int': 3909} |
| `x11vncPssKb` | {'int': 3909} |
| `xfcePanelPssKb` | {'int': 3909} |
| `xfwm4PssKb` | {'int': 3909} |
| `xvfbPssKb` | {'int': 3909} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 824} |
| `kind` | {'str': 824} |
| `source` | {'str': 824} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3909 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
