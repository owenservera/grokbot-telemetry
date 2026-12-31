# sandbox_telemetry_parse — 2026-12-31 20:43:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5166230 lines=7369
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3333 |
| `process_role_sample` | 3333 |
| `store_fuse_start` | 691 |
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
| `chromeBrowserPssKb` | {'int': 3333} |
| `chromeGpuPssKb` | {'int': 3333} |
| `chromeOtherPssKb` | {'int': 3333} |
| `chromeProcesses` | {'int': 3333} |
| `chromeProfiles` | {'int': 3333} |
| `chromeRendererMaxPssKb` | {'int': 3333} |
| `chromeRendererPssKb` | {'int': 3333} |
| `chromeRenderers` | {'int': 3333} |
| `chromeTabs` | {'int': 3333} |
| `chromeTabsProbedProfiles` | {'int': 3333} |
| `chromeUtilityPssKb` | {'int': 3333} |
| `desktopPssKb` | {'int': 3333} |
| `hostPssKb` | {'int': 3333} |
| `initMode` | {'str': 3333} |
| `kind` | {'str': 3333} |
| `memAvailableKb` | {'int': 3333} |
| `memTotalKb` | {'int': 3333} |
| `memoryTuning` | {'bool': 3333} |
| `otherPssKb` | {'int': 3333} |
| `processes` | {'int': 3333} |
| `pssFallbackProcesses` | {'int': 3333} |
| `pssShmemKb` | {'int': 3333} |
| `shmemKb` | {'int': 3333} |
| `systemdProcesses` | {'int': 3333} |
| `systemdPssKb` | {'int': 3333} |
| `tmpfsDevShmKb` | {'int': 3333} |
| `tmpfsOtherKb` | {'int': 3333} |
| `tmpfsRunKb` | {'int': 3333} |
| `tmpfsRunUserKb` | {'int': 3333} |
| `tmpfsTailnetKb` | {'int': 3333} |
| `tmpfsTotalUsedKb` | {'int': 3333} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3333} |
| `boundedLogPssKb` | {'int': 3333} |
| `boxNodeOtherPssKb` | {'int': 3333} |
| `boxSystemPssKb` | {'int': 3333} |
| `cookiePersistPssKb` | {'int': 3333} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3333} |
| `desktopOtherPssKb` | {'int': 3333} |
| `egressTunnelPssKb` | {'int': 3333} |
| `execDaemonPrimaryPssKb` | {'int': 3333} |
| `execDaemonWindowProcesses` | {'int': 3333} |
| `execDaemonWindowPssKb` | {'int': 3333} |
| `exitWatchPssKb` | {'int': 3333} |
| `kind` | {'str': 3333} |
| `memoryTuning` | {'bool': 3333} |
| `memoryWatchPssKb` | {'int': 3333} |
| `picomPssKb` | {'int': 3333} |
| `playwrightServerPssKb` | {'int': 3333} |
| `playwrightWorkerPssKb` | {'int': 3333} |
| `sandHostPssKb` | {'int': 3333} |
| `sessionSyncPssKb` | {'int': 3333} |
| `storeFusePssKb` | {'int': 3333} |
| `supervisorPssKb` | {'int': 3333} |
| `systemdJournaldPssKb` | {'int': 3333} |
| `systemdOtherPssKb` | {'int': 3333} |
| `trustAnchorsPssKb` | {'int': 3333} |
| `uaGovernorPssKb` | {'int': 3333} |
| `unrecognizedNodeProcesses` | {'int': 3333} |
| `unrecognizedNodePssKb` | {'int': 3333} |
| `unrecognizedOtherPssKb` | {'int': 3333} |
| `webBotAuthPssKb` | {'int': 3333} |
| `websockifyPssKb` | {'int': 3333} |
| `windowRouterPssKb` | {'int': 3333} |
| `x11vncPssKb` | {'int': 3333} |
| `xfcePanelPssKb` | {'int': 3333} |
| `xfwm4PssKb` | {'int': 3333} |
| `xvfbPssKb` | {'int': 3333} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 691} |
| `kind` | {'str': 691} |
| `source` | {'str': 691} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3333 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
