# sandbox_telemetry_parse — 2026-12-31 07:08:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4307632 lines=6127
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2780 |
| `process_role_sample` | 2780 |
| `store_fuse_start` | 555 |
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
| `chromeBrowserPssKb` | {'int': 2780} |
| `chromeGpuPssKb` | {'int': 2780} |
| `chromeOtherPssKb` | {'int': 2780} |
| `chromeProcesses` | {'int': 2780} |
| `chromeProfiles` | {'int': 2780} |
| `chromeRendererMaxPssKb` | {'int': 2780} |
| `chromeRendererPssKb` | {'int': 2780} |
| `chromeRenderers` | {'int': 2780} |
| `chromeTabs` | {'int': 2780} |
| `chromeTabsProbedProfiles` | {'int': 2780} |
| `chromeUtilityPssKb` | {'int': 2780} |
| `desktopPssKb` | {'int': 2780} |
| `hostPssKb` | {'int': 2780} |
| `initMode` | {'str': 2780} |
| `kind` | {'str': 2780} |
| `memAvailableKb` | {'int': 2780} |
| `memTotalKb` | {'int': 2780} |
| `memoryTuning` | {'bool': 2780} |
| `otherPssKb` | {'int': 2780} |
| `processes` | {'int': 2780} |
| `pssFallbackProcesses` | {'int': 2780} |
| `pssShmemKb` | {'int': 2780} |
| `shmemKb` | {'int': 2780} |
| `systemdProcesses` | {'int': 2780} |
| `systemdPssKb` | {'int': 2780} |
| `tmpfsDevShmKb` | {'int': 2780} |
| `tmpfsOtherKb` | {'int': 2780} |
| `tmpfsRunKb` | {'int': 2780} |
| `tmpfsRunUserKb` | {'int': 2780} |
| `tmpfsTailnetKb` | {'int': 2780} |
| `tmpfsTotalUsedKb` | {'int': 2780} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2780} |
| `boundedLogPssKb` | {'int': 2780} |
| `boxNodeOtherPssKb` | {'int': 2780} |
| `boxSystemPssKb` | {'int': 2780} |
| `cookiePersistPssKb` | {'int': 2780} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2780} |
| `desktopOtherPssKb` | {'int': 2780} |
| `egressTunnelPssKb` | {'int': 2780} |
| `execDaemonPrimaryPssKb` | {'int': 2780} |
| `execDaemonWindowProcesses` | {'int': 2780} |
| `execDaemonWindowPssKb` | {'int': 2780} |
| `exitWatchPssKb` | {'int': 2780} |
| `kind` | {'str': 2780} |
| `memoryTuning` | {'bool': 2780} |
| `memoryWatchPssKb` | {'int': 2780} |
| `picomPssKb` | {'int': 2780} |
| `playwrightServerPssKb` | {'int': 2780} |
| `playwrightWorkerPssKb` | {'int': 2780} |
| `sandHostPssKb` | {'int': 2780} |
| `sessionSyncPssKb` | {'int': 2780} |
| `storeFusePssKb` | {'int': 2780} |
| `supervisorPssKb` | {'int': 2780} |
| `systemdJournaldPssKb` | {'int': 2780} |
| `systemdOtherPssKb` | {'int': 2780} |
| `trustAnchorsPssKb` | {'int': 2780} |
| `uaGovernorPssKb` | {'int': 2780} |
| `unrecognizedNodeProcesses` | {'int': 2780} |
| `unrecognizedNodePssKb` | {'int': 2780} |
| `unrecognizedOtherPssKb` | {'int': 2780} |
| `webBotAuthPssKb` | {'int': 2780} |
| `websockifyPssKb` | {'int': 2780} |
| `windowRouterPssKb` | {'int': 2780} |
| `x11vncPssKb` | {'int': 2780} |
| `xfcePanelPssKb` | {'int': 2780} |
| `xfwm4PssKb` | {'int': 2780} |
| `xvfbPssKb` | {'int': 2780} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 555} |
| `kind` | {'str': 555} |
| `source` | {'str': 555} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2780 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
