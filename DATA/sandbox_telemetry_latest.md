# sandbox_telemetry_parse — 2027-01-01 02:59:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5572508 lines=7952
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3595 |
| `process_role_sample` | 3595 |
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
| `chromeBrowserPssKb` | {'int': 3595} |
| `chromeGpuPssKb` | {'int': 3595} |
| `chromeOtherPssKb` | {'int': 3595} |
| `chromeProcesses` | {'int': 3595} |
| `chromeProfiles` | {'int': 3595} |
| `chromeRendererMaxPssKb` | {'int': 3595} |
| `chromeRendererPssKb` | {'int': 3595} |
| `chromeRenderers` | {'int': 3595} |
| `chromeTabs` | {'int': 3595} |
| `chromeTabsProbedProfiles` | {'int': 3595} |
| `chromeUtilityPssKb` | {'int': 3595} |
| `desktopPssKb` | {'int': 3595} |
| `hostPssKb` | {'int': 3595} |
| `initMode` | {'str': 3595} |
| `kind` | {'str': 3595} |
| `memAvailableKb` | {'int': 3595} |
| `memTotalKb` | {'int': 3595} |
| `memoryTuning` | {'bool': 3595} |
| `otherPssKb` | {'int': 3595} |
| `processes` | {'int': 3595} |
| `pssFallbackProcesses` | {'int': 3595} |
| `pssShmemKb` | {'int': 3595} |
| `shmemKb` | {'int': 3595} |
| `systemdProcesses` | {'int': 3595} |
| `systemdPssKb` | {'int': 3595} |
| `tmpfsDevShmKb` | {'int': 3595} |
| `tmpfsOtherKb` | {'int': 3595} |
| `tmpfsRunKb` | {'int': 3595} |
| `tmpfsRunUserKb` | {'int': 3595} |
| `tmpfsTailnetKb` | {'int': 3595} |
| `tmpfsTotalUsedKb` | {'int': 3595} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3595} |
| `boundedLogPssKb` | {'int': 3595} |
| `boxNodeOtherPssKb` | {'int': 3595} |
| `boxSystemPssKb` | {'int': 3595} |
| `cookiePersistPssKb` | {'int': 3595} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3595} |
| `desktopOtherPssKb` | {'int': 3595} |
| `egressTunnelPssKb` | {'int': 3595} |
| `execDaemonPrimaryPssKb` | {'int': 3595} |
| `execDaemonWindowProcesses` | {'int': 3595} |
| `execDaemonWindowPssKb` | {'int': 3595} |
| `exitWatchPssKb` | {'int': 3595} |
| `kind` | {'str': 3595} |
| `memoryTuning` | {'bool': 3595} |
| `memoryWatchPssKb` | {'int': 3595} |
| `picomPssKb` | {'int': 3595} |
| `playwrightServerPssKb` | {'int': 3595} |
| `playwrightWorkerPssKb` | {'int': 3595} |
| `sandHostPssKb` | {'int': 3595} |
| `sessionSyncPssKb` | {'int': 3595} |
| `storeFusePssKb` | {'int': 3595} |
| `supervisorPssKb` | {'int': 3595} |
| `systemdJournaldPssKb` | {'int': 3595} |
| `systemdOtherPssKb` | {'int': 3595} |
| `trustAnchorsPssKb` | {'int': 3595} |
| `uaGovernorPssKb` | {'int': 3595} |
| `unrecognizedNodeProcesses` | {'int': 3595} |
| `unrecognizedNodePssKb` | {'int': 3595} |
| `unrecognizedOtherPssKb` | {'int': 3595} |
| `webBotAuthPssKb` | {'int': 3595} |
| `websockifyPssKb` | {'int': 3595} |
| `windowRouterPssKb` | {'int': 3595} |
| `x11vncPssKb` | {'int': 3595} |
| `xfcePanelPssKb` | {'int': 3595} |
| `xfwm4PssKb` | {'int': 3595} |
| `xvfbPssKb` | {'int': 3595} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 750} |
| `kind` | {'str': 750} |
| `source` | {'str': 750} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3595 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
