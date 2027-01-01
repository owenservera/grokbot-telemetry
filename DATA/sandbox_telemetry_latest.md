# sandbox_telemetry_parse — 2027-01-01 09:27:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5990176 lines=8556
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3864 |
| `process_role_sample` | 3864 |
| `store_fuse_start` | 816 |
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
| `chromeBrowserPssKb` | {'int': 3864} |
| `chromeGpuPssKb` | {'int': 3864} |
| `chromeOtherPssKb` | {'int': 3864} |
| `chromeProcesses` | {'int': 3864} |
| `chromeProfiles` | {'int': 3864} |
| `chromeRendererMaxPssKb` | {'int': 3864} |
| `chromeRendererPssKb` | {'int': 3864} |
| `chromeRenderers` | {'int': 3864} |
| `chromeTabs` | {'int': 3864} |
| `chromeTabsProbedProfiles` | {'int': 3864} |
| `chromeUtilityPssKb` | {'int': 3864} |
| `desktopPssKb` | {'int': 3864} |
| `hostPssKb` | {'int': 3864} |
| `initMode` | {'str': 3864} |
| `kind` | {'str': 3864} |
| `memAvailableKb` | {'int': 3864} |
| `memTotalKb` | {'int': 3864} |
| `memoryTuning` | {'bool': 3864} |
| `otherPssKb` | {'int': 3864} |
| `processes` | {'int': 3864} |
| `pssFallbackProcesses` | {'int': 3864} |
| `pssShmemKb` | {'int': 3864} |
| `shmemKb` | {'int': 3864} |
| `systemdProcesses` | {'int': 3864} |
| `systemdPssKb` | {'int': 3864} |
| `tmpfsDevShmKb` | {'int': 3864} |
| `tmpfsOtherKb` | {'int': 3864} |
| `tmpfsRunKb` | {'int': 3864} |
| `tmpfsRunUserKb` | {'int': 3864} |
| `tmpfsTailnetKb` | {'int': 3864} |
| `tmpfsTotalUsedKb` | {'int': 3864} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3864} |
| `boundedLogPssKb` | {'int': 3864} |
| `boxNodeOtherPssKb` | {'int': 3864} |
| `boxSystemPssKb` | {'int': 3864} |
| `cookiePersistPssKb` | {'int': 3864} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3864} |
| `desktopOtherPssKb` | {'int': 3864} |
| `egressTunnelPssKb` | {'int': 3864} |
| `execDaemonPrimaryPssKb` | {'int': 3864} |
| `execDaemonWindowProcesses` | {'int': 3864} |
| `execDaemonWindowPssKb` | {'int': 3864} |
| `exitWatchPssKb` | {'int': 3864} |
| `kind` | {'str': 3864} |
| `memoryTuning` | {'bool': 3864} |
| `memoryWatchPssKb` | {'int': 3864} |
| `picomPssKb` | {'int': 3864} |
| `playwrightServerPssKb` | {'int': 3864} |
| `playwrightWorkerPssKb` | {'int': 3864} |
| `sandHostPssKb` | {'int': 3864} |
| `sessionSyncPssKb` | {'int': 3864} |
| `storeFusePssKb` | {'int': 3864} |
| `supervisorPssKb` | {'int': 3864} |
| `systemdJournaldPssKb` | {'int': 3864} |
| `systemdOtherPssKb` | {'int': 3864} |
| `trustAnchorsPssKb` | {'int': 3864} |
| `uaGovernorPssKb` | {'int': 3864} |
| `unrecognizedNodeProcesses` | {'int': 3864} |
| `unrecognizedNodePssKb` | {'int': 3864} |
| `unrecognizedOtherPssKb` | {'int': 3864} |
| `webBotAuthPssKb` | {'int': 3864} |
| `websockifyPssKb` | {'int': 3864} |
| `windowRouterPssKb` | {'int': 3864} |
| `x11vncPssKb` | {'int': 3864} |
| `xfcePanelPssKb` | {'int': 3864} |
| `xfwm4PssKb` | {'int': 3864} |
| `xvfbPssKb` | {'int': 3864} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 816} |
| `kind` | {'str': 816} |
| `source` | {'str': 816} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3864 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
