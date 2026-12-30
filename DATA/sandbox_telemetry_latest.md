# sandbox_telemetry_parse — 2026-12-30 02:01:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2390563 lines=3397
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1543 |
| `process_role_sample` | 1543 |
| `store_fuse_start` | 303 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1543} |
| `chromeGpuPssKb` | {'int': 1543} |
| `chromeOtherPssKb` | {'int': 1543} |
| `chromeProcesses` | {'int': 1543} |
| `chromeProfiles` | {'int': 1543} |
| `chromeRendererMaxPssKb` | {'int': 1543} |
| `chromeRendererPssKb` | {'int': 1543} |
| `chromeRenderers` | {'int': 1543} |
| `chromeTabs` | {'int': 1543} |
| `chromeTabsProbedProfiles` | {'int': 1543} |
| `chromeUtilityPssKb` | {'int': 1543} |
| `desktopPssKb` | {'int': 1543} |
| `hostPssKb` | {'int': 1543} |
| `initMode` | {'str': 1543} |
| `kind` | {'str': 1543} |
| `memAvailableKb` | {'int': 1543} |
| `memTotalKb` | {'int': 1543} |
| `memoryTuning` | {'bool': 1543} |
| `otherPssKb` | {'int': 1543} |
| `processes` | {'int': 1543} |
| `pssFallbackProcesses` | {'int': 1543} |
| `pssShmemKb` | {'int': 1543} |
| `shmemKb` | {'int': 1543} |
| `systemdProcesses` | {'int': 1543} |
| `systemdPssKb` | {'int': 1543} |
| `tmpfsDevShmKb` | {'int': 1543} |
| `tmpfsOtherKb` | {'int': 1543} |
| `tmpfsRunKb` | {'int': 1543} |
| `tmpfsRunUserKb` | {'int': 1543} |
| `tmpfsTailnetKb` | {'int': 1543} |
| `tmpfsTotalUsedKb` | {'int': 1543} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1543} |
| `boundedLogPssKb` | {'int': 1543} |
| `boxNodeOtherPssKb` | {'int': 1543} |
| `boxSystemPssKb` | {'int': 1543} |
| `cookiePersistPssKb` | {'int': 1543} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1543} |
| `desktopOtherPssKb` | {'int': 1543} |
| `egressTunnelPssKb` | {'int': 1543} |
| `execDaemonPrimaryPssKb` | {'int': 1543} |
| `execDaemonWindowProcesses` | {'int': 1543} |
| `execDaemonWindowPssKb` | {'int': 1543} |
| `exitWatchPssKb` | {'int': 1543} |
| `kind` | {'str': 1543} |
| `memoryTuning` | {'bool': 1543} |
| `memoryWatchPssKb` | {'int': 1543} |
| `picomPssKb` | {'int': 1543} |
| `playwrightServerPssKb` | {'int': 1543} |
| `playwrightWorkerPssKb` | {'int': 1543} |
| `sandHostPssKb` | {'int': 1543} |
| `sessionSyncPssKb` | {'int': 1543} |
| `storeFusePssKb` | {'int': 1543} |
| `supervisorPssKb` | {'int': 1543} |
| `systemdJournaldPssKb` | {'int': 1543} |
| `systemdOtherPssKb` | {'int': 1543} |
| `trustAnchorsPssKb` | {'int': 1543} |
| `uaGovernorPssKb` | {'int': 1543} |
| `unrecognizedNodeProcesses` | {'int': 1543} |
| `unrecognizedNodePssKb` | {'int': 1543} |
| `unrecognizedOtherPssKb` | {'int': 1543} |
| `webBotAuthPssKb` | {'int': 1543} |
| `websockifyPssKb` | {'int': 1543} |
| `windowRouterPssKb` | {'int': 1543} |
| `x11vncPssKb` | {'int': 1543} |
| `xfcePanelPssKb` | {'int': 1543} |
| `xfwm4PssKb` | {'int': 1543} |
| `xvfbPssKb` | {'int': 1543} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 303} |
| `kind` | {'str': 303} |
| `source` | {'str': 303} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1543 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
