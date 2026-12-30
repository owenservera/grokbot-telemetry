# sandbox_telemetry_parse — 2026-12-30 11:07:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2997502 lines=4255
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1935 |
| `process_role_sample` | 1935 |
| `store_fuse_start` | 377 |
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
| `chromeBrowserPssKb` | {'int': 1935} |
| `chromeGpuPssKb` | {'int': 1935} |
| `chromeOtherPssKb` | {'int': 1935} |
| `chromeProcesses` | {'int': 1935} |
| `chromeProfiles` | {'int': 1935} |
| `chromeRendererMaxPssKb` | {'int': 1935} |
| `chromeRendererPssKb` | {'int': 1935} |
| `chromeRenderers` | {'int': 1935} |
| `chromeTabs` | {'int': 1935} |
| `chromeTabsProbedProfiles` | {'int': 1935} |
| `chromeUtilityPssKb` | {'int': 1935} |
| `desktopPssKb` | {'int': 1935} |
| `hostPssKb` | {'int': 1935} |
| `initMode` | {'str': 1935} |
| `kind` | {'str': 1935} |
| `memAvailableKb` | {'int': 1935} |
| `memTotalKb` | {'int': 1935} |
| `memoryTuning` | {'bool': 1935} |
| `otherPssKb` | {'int': 1935} |
| `processes` | {'int': 1935} |
| `pssFallbackProcesses` | {'int': 1935} |
| `pssShmemKb` | {'int': 1935} |
| `shmemKb` | {'int': 1935} |
| `systemdProcesses` | {'int': 1935} |
| `systemdPssKb` | {'int': 1935} |
| `tmpfsDevShmKb` | {'int': 1935} |
| `tmpfsOtherKb` | {'int': 1935} |
| `tmpfsRunKb` | {'int': 1935} |
| `tmpfsRunUserKb` | {'int': 1935} |
| `tmpfsTailnetKb` | {'int': 1935} |
| `tmpfsTotalUsedKb` | {'int': 1935} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1935} |
| `boundedLogPssKb` | {'int': 1935} |
| `boxNodeOtherPssKb` | {'int': 1935} |
| `boxSystemPssKb` | {'int': 1935} |
| `cookiePersistPssKb` | {'int': 1935} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1935} |
| `desktopOtherPssKb` | {'int': 1935} |
| `egressTunnelPssKb` | {'int': 1935} |
| `execDaemonPrimaryPssKb` | {'int': 1935} |
| `execDaemonWindowProcesses` | {'int': 1935} |
| `execDaemonWindowPssKb` | {'int': 1935} |
| `exitWatchPssKb` | {'int': 1935} |
| `kind` | {'str': 1935} |
| `memoryTuning` | {'bool': 1935} |
| `memoryWatchPssKb` | {'int': 1935} |
| `picomPssKb` | {'int': 1935} |
| `playwrightServerPssKb` | {'int': 1935} |
| `playwrightWorkerPssKb` | {'int': 1935} |
| `sandHostPssKb` | {'int': 1935} |
| `sessionSyncPssKb` | {'int': 1935} |
| `storeFusePssKb` | {'int': 1935} |
| `supervisorPssKb` | {'int': 1935} |
| `systemdJournaldPssKb` | {'int': 1935} |
| `systemdOtherPssKb` | {'int': 1935} |
| `trustAnchorsPssKb` | {'int': 1935} |
| `uaGovernorPssKb` | {'int': 1935} |
| `unrecognizedNodeProcesses` | {'int': 1935} |
| `unrecognizedNodePssKb` | {'int': 1935} |
| `unrecognizedOtherPssKb` | {'int': 1935} |
| `webBotAuthPssKb` | {'int': 1935} |
| `websockifyPssKb` | {'int': 1935} |
| `windowRouterPssKb` | {'int': 1935} |
| `x11vncPssKb` | {'int': 1935} |
| `xfcePanelPssKb` | {'int': 1935} |
| `xfwm4PssKb` | {'int': 1935} |
| `xvfbPssKb` | {'int': 1935} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 377} |
| `kind` | {'str': 377} |
| `source` | {'str': 377} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1935 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
