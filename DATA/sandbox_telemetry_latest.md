# sandbox_telemetry_parse — 2026-12-31 07:12:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4309239 lines=6130
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2781 |
| `process_role_sample` | 2781 |
| `store_fuse_start` | 556 |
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
| `chromeBrowserPssKb` | {'int': 2781} |
| `chromeGpuPssKb` | {'int': 2781} |
| `chromeOtherPssKb` | {'int': 2781} |
| `chromeProcesses` | {'int': 2781} |
| `chromeProfiles` | {'int': 2781} |
| `chromeRendererMaxPssKb` | {'int': 2781} |
| `chromeRendererPssKb` | {'int': 2781} |
| `chromeRenderers` | {'int': 2781} |
| `chromeTabs` | {'int': 2781} |
| `chromeTabsProbedProfiles` | {'int': 2781} |
| `chromeUtilityPssKb` | {'int': 2781} |
| `desktopPssKb` | {'int': 2781} |
| `hostPssKb` | {'int': 2781} |
| `initMode` | {'str': 2781} |
| `kind` | {'str': 2781} |
| `memAvailableKb` | {'int': 2781} |
| `memTotalKb` | {'int': 2781} |
| `memoryTuning` | {'bool': 2781} |
| `otherPssKb` | {'int': 2781} |
| `processes` | {'int': 2781} |
| `pssFallbackProcesses` | {'int': 2781} |
| `pssShmemKb` | {'int': 2781} |
| `shmemKb` | {'int': 2781} |
| `systemdProcesses` | {'int': 2781} |
| `systemdPssKb` | {'int': 2781} |
| `tmpfsDevShmKb` | {'int': 2781} |
| `tmpfsOtherKb` | {'int': 2781} |
| `tmpfsRunKb` | {'int': 2781} |
| `tmpfsRunUserKb` | {'int': 2781} |
| `tmpfsTailnetKb` | {'int': 2781} |
| `tmpfsTotalUsedKb` | {'int': 2781} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2781} |
| `boundedLogPssKb` | {'int': 2781} |
| `boxNodeOtherPssKb` | {'int': 2781} |
| `boxSystemPssKb` | {'int': 2781} |
| `cookiePersistPssKb` | {'int': 2781} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2781} |
| `desktopOtherPssKb` | {'int': 2781} |
| `egressTunnelPssKb` | {'int': 2781} |
| `execDaemonPrimaryPssKb` | {'int': 2781} |
| `execDaemonWindowProcesses` | {'int': 2781} |
| `execDaemonWindowPssKb` | {'int': 2781} |
| `exitWatchPssKb` | {'int': 2781} |
| `kind` | {'str': 2781} |
| `memoryTuning` | {'bool': 2781} |
| `memoryWatchPssKb` | {'int': 2781} |
| `picomPssKb` | {'int': 2781} |
| `playwrightServerPssKb` | {'int': 2781} |
| `playwrightWorkerPssKb` | {'int': 2781} |
| `sandHostPssKb` | {'int': 2781} |
| `sessionSyncPssKb` | {'int': 2781} |
| `storeFusePssKb` | {'int': 2781} |
| `supervisorPssKb` | {'int': 2781} |
| `systemdJournaldPssKb` | {'int': 2781} |
| `systemdOtherPssKb` | {'int': 2781} |
| `trustAnchorsPssKb` | {'int': 2781} |
| `uaGovernorPssKb` | {'int': 2781} |
| `unrecognizedNodeProcesses` | {'int': 2781} |
| `unrecognizedNodePssKb` | {'int': 2781} |
| `unrecognizedOtherPssKb` | {'int': 2781} |
| `webBotAuthPssKb` | {'int': 2781} |
| `websockifyPssKb` | {'int': 2781} |
| `windowRouterPssKb` | {'int': 2781} |
| `x11vncPssKb` | {'int': 2781} |
| `xfcePanelPssKb` | {'int': 2781} |
| `xfwm4PssKb` | {'int': 2781} |
| `xvfbPssKb` | {'int': 2781} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 556} |
| `kind` | {'str': 556} |
| `source` | {'str': 556} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2781 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
