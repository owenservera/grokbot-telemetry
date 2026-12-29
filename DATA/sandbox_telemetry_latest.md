# sandbox_telemetry_parse — 2026-12-29 10:52:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1385742 lines=1975
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 894 |
| `process_role_sample` | 894 |
| `store_fuse_start` | 179 |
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
| `chromeBrowserPssKb` | {'int': 894} |
| `chromeGpuPssKb` | {'int': 894} |
| `chromeOtherPssKb` | {'int': 894} |
| `chromeProcesses` | {'int': 894} |
| `chromeProfiles` | {'int': 894} |
| `chromeRendererMaxPssKb` | {'int': 894} |
| `chromeRendererPssKb` | {'int': 894} |
| `chromeRenderers` | {'int': 894} |
| `chromeTabs` | {'int': 894} |
| `chromeTabsProbedProfiles` | {'int': 894} |
| `chromeUtilityPssKb` | {'int': 894} |
| `desktopPssKb` | {'int': 894} |
| `hostPssKb` | {'int': 894} |
| `initMode` | {'str': 894} |
| `kind` | {'str': 894} |
| `memAvailableKb` | {'int': 894} |
| `memTotalKb` | {'int': 894} |
| `memoryTuning` | {'bool': 894} |
| `otherPssKb` | {'int': 894} |
| `processes` | {'int': 894} |
| `pssFallbackProcesses` | {'int': 894} |
| `pssShmemKb` | {'int': 894} |
| `shmemKb` | {'int': 894} |
| `systemdProcesses` | {'int': 894} |
| `systemdPssKb` | {'int': 894} |
| `tmpfsDevShmKb` | {'int': 894} |
| `tmpfsOtherKb` | {'int': 894} |
| `tmpfsRunKb` | {'int': 894} |
| `tmpfsRunUserKb` | {'int': 894} |
| `tmpfsTailnetKb` | {'int': 894} |
| `tmpfsTotalUsedKb` | {'int': 894} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 894} |
| `boundedLogPssKb` | {'int': 894} |
| `boxNodeOtherPssKb` | {'int': 894} |
| `boxSystemPssKb` | {'int': 894} |
| `cookiePersistPssKb` | {'int': 894} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 894} |
| `desktopOtherPssKb` | {'int': 894} |
| `egressTunnelPssKb` | {'int': 894} |
| `execDaemonPrimaryPssKb` | {'int': 894} |
| `execDaemonWindowProcesses` | {'int': 894} |
| `execDaemonWindowPssKb` | {'int': 894} |
| `exitWatchPssKb` | {'int': 894} |
| `kind` | {'str': 894} |
| `memoryTuning` | {'bool': 894} |
| `memoryWatchPssKb` | {'int': 894} |
| `picomPssKb` | {'int': 894} |
| `playwrightServerPssKb` | {'int': 894} |
| `playwrightWorkerPssKb` | {'int': 894} |
| `sandHostPssKb` | {'int': 894} |
| `sessionSyncPssKb` | {'int': 894} |
| `storeFusePssKb` | {'int': 894} |
| `supervisorPssKb` | {'int': 894} |
| `systemdJournaldPssKb` | {'int': 894} |
| `systemdOtherPssKb` | {'int': 894} |
| `trustAnchorsPssKb` | {'int': 894} |
| `uaGovernorPssKb` | {'int': 894} |
| `unrecognizedNodeProcesses` | {'int': 894} |
| `unrecognizedNodePssKb` | {'int': 894} |
| `unrecognizedOtherPssKb` | {'int': 894} |
| `webBotAuthPssKb` | {'int': 894} |
| `websockifyPssKb` | {'int': 894} |
| `windowRouterPssKb` | {'int': 894} |
| `x11vncPssKb` | {'int': 894} |
| `xfcePanelPssKb` | {'int': 894} |
| `xfwm4PssKb` | {'int': 894} |
| `xvfbPssKb` | {'int': 894} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 179} |
| `kind` | {'str': 179} |
| `source` | {'str': 179} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=894 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
