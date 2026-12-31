# sandbox_telemetry_parse — 2026-12-31 05:31:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4199323 lines=5975
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2710 |
| `process_role_sample` | 2710 |
| `store_fuse_start` | 543 |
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
| `chromeBrowserPssKb` | {'int': 2710} |
| `chromeGpuPssKb` | {'int': 2710} |
| `chromeOtherPssKb` | {'int': 2710} |
| `chromeProcesses` | {'int': 2710} |
| `chromeProfiles` | {'int': 2710} |
| `chromeRendererMaxPssKb` | {'int': 2710} |
| `chromeRendererPssKb` | {'int': 2710} |
| `chromeRenderers` | {'int': 2710} |
| `chromeTabs` | {'int': 2710} |
| `chromeTabsProbedProfiles` | {'int': 2710} |
| `chromeUtilityPssKb` | {'int': 2710} |
| `desktopPssKb` | {'int': 2710} |
| `hostPssKb` | {'int': 2710} |
| `initMode` | {'str': 2710} |
| `kind` | {'str': 2710} |
| `memAvailableKb` | {'int': 2710} |
| `memTotalKb` | {'int': 2710} |
| `memoryTuning` | {'bool': 2710} |
| `otherPssKb` | {'int': 2710} |
| `processes` | {'int': 2710} |
| `pssFallbackProcesses` | {'int': 2710} |
| `pssShmemKb` | {'int': 2710} |
| `shmemKb` | {'int': 2710} |
| `systemdProcesses` | {'int': 2710} |
| `systemdPssKb` | {'int': 2710} |
| `tmpfsDevShmKb` | {'int': 2710} |
| `tmpfsOtherKb` | {'int': 2710} |
| `tmpfsRunKb` | {'int': 2710} |
| `tmpfsRunUserKb` | {'int': 2710} |
| `tmpfsTailnetKb` | {'int': 2710} |
| `tmpfsTotalUsedKb` | {'int': 2710} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2710} |
| `boundedLogPssKb` | {'int': 2710} |
| `boxNodeOtherPssKb` | {'int': 2710} |
| `boxSystemPssKb` | {'int': 2710} |
| `cookiePersistPssKb` | {'int': 2710} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2710} |
| `desktopOtherPssKb` | {'int': 2710} |
| `egressTunnelPssKb` | {'int': 2710} |
| `execDaemonPrimaryPssKb` | {'int': 2710} |
| `execDaemonWindowProcesses` | {'int': 2710} |
| `execDaemonWindowPssKb` | {'int': 2710} |
| `exitWatchPssKb` | {'int': 2710} |
| `kind` | {'str': 2710} |
| `memoryTuning` | {'bool': 2710} |
| `memoryWatchPssKb` | {'int': 2710} |
| `picomPssKb` | {'int': 2710} |
| `playwrightServerPssKb` | {'int': 2710} |
| `playwrightWorkerPssKb` | {'int': 2710} |
| `sandHostPssKb` | {'int': 2710} |
| `sessionSyncPssKb` | {'int': 2710} |
| `storeFusePssKb` | {'int': 2710} |
| `supervisorPssKb` | {'int': 2710} |
| `systemdJournaldPssKb` | {'int': 2710} |
| `systemdOtherPssKb` | {'int': 2710} |
| `trustAnchorsPssKb` | {'int': 2710} |
| `uaGovernorPssKb` | {'int': 2710} |
| `unrecognizedNodeProcesses` | {'int': 2710} |
| `unrecognizedNodePssKb` | {'int': 2710} |
| `unrecognizedOtherPssKb` | {'int': 2710} |
| `webBotAuthPssKb` | {'int': 2710} |
| `websockifyPssKb` | {'int': 2710} |
| `windowRouterPssKb` | {'int': 2710} |
| `x11vncPssKb` | {'int': 2710} |
| `xfcePanelPssKb` | {'int': 2710} |
| `xfwm4PssKb` | {'int': 2710} |
| `xvfbPssKb` | {'int': 2710} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 543} |
| `kind` | {'str': 543} |
| `source` | {'str': 543} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2710 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
