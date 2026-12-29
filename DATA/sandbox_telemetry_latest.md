# sandbox_telemetry_parse — 2026-12-29 09:23:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1283305 lines=1827
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 828 |
| `process_role_sample` | 828 |
| `store_fuse_start` | 163 |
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
| `chromeBrowserPssKb` | {'int': 828} |
| `chromeGpuPssKb` | {'int': 828} |
| `chromeOtherPssKb` | {'int': 828} |
| `chromeProcesses` | {'int': 828} |
| `chromeProfiles` | {'int': 828} |
| `chromeRendererMaxPssKb` | {'int': 828} |
| `chromeRendererPssKb` | {'int': 828} |
| `chromeRenderers` | {'int': 828} |
| `chromeTabs` | {'int': 828} |
| `chromeTabsProbedProfiles` | {'int': 828} |
| `chromeUtilityPssKb` | {'int': 828} |
| `desktopPssKb` | {'int': 828} |
| `hostPssKb` | {'int': 828} |
| `initMode` | {'str': 828} |
| `kind` | {'str': 828} |
| `memAvailableKb` | {'int': 828} |
| `memTotalKb` | {'int': 828} |
| `memoryTuning` | {'bool': 828} |
| `otherPssKb` | {'int': 828} |
| `processes` | {'int': 828} |
| `pssFallbackProcesses` | {'int': 828} |
| `pssShmemKb` | {'int': 828} |
| `shmemKb` | {'int': 828} |
| `systemdProcesses` | {'int': 828} |
| `systemdPssKb` | {'int': 828} |
| `tmpfsDevShmKb` | {'int': 828} |
| `tmpfsOtherKb` | {'int': 828} |
| `tmpfsRunKb` | {'int': 828} |
| `tmpfsRunUserKb` | {'int': 828} |
| `tmpfsTailnetKb` | {'int': 828} |
| `tmpfsTotalUsedKb` | {'int': 828} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 828} |
| `boundedLogPssKb` | {'int': 828} |
| `boxNodeOtherPssKb` | {'int': 828} |
| `boxSystemPssKb` | {'int': 828} |
| `cookiePersistPssKb` | {'int': 828} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 828} |
| `desktopOtherPssKb` | {'int': 828} |
| `egressTunnelPssKb` | {'int': 828} |
| `execDaemonPrimaryPssKb` | {'int': 828} |
| `execDaemonWindowProcesses` | {'int': 828} |
| `execDaemonWindowPssKb` | {'int': 828} |
| `exitWatchPssKb` | {'int': 828} |
| `kind` | {'str': 828} |
| `memoryTuning` | {'bool': 828} |
| `memoryWatchPssKb` | {'int': 828} |
| `picomPssKb` | {'int': 828} |
| `playwrightServerPssKb` | {'int': 828} |
| `playwrightWorkerPssKb` | {'int': 828} |
| `sandHostPssKb` | {'int': 828} |
| `sessionSyncPssKb` | {'int': 828} |
| `storeFusePssKb` | {'int': 828} |
| `supervisorPssKb` | {'int': 828} |
| `systemdJournaldPssKb` | {'int': 828} |
| `systemdOtherPssKb` | {'int': 828} |
| `trustAnchorsPssKb` | {'int': 828} |
| `uaGovernorPssKb` | {'int': 828} |
| `unrecognizedNodeProcesses` | {'int': 828} |
| `unrecognizedNodePssKb` | {'int': 828} |
| `unrecognizedOtherPssKb` | {'int': 828} |
| `webBotAuthPssKb` | {'int': 828} |
| `websockifyPssKb` | {'int': 828} |
| `windowRouterPssKb` | {'int': 828} |
| `x11vncPssKb` | {'int': 828} |
| `xfcePanelPssKb` | {'int': 828} |
| `xfwm4PssKb` | {'int': 828} |
| `xvfbPssKb` | {'int': 828} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 163} |
| `kind` | {'str': 163} |
| `source` | {'str': 163} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=828 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
