# sandbox_telemetry_parse — 2026-12-31 10:24:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4507865 lines=6416
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2909 |
| `process_role_sample` | 2909 |
| `store_fuse_start` | 586 |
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
| `chromeBrowserPssKb` | {'int': 2909} |
| `chromeGpuPssKb` | {'int': 2909} |
| `chromeOtherPssKb` | {'int': 2909} |
| `chromeProcesses` | {'int': 2909} |
| `chromeProfiles` | {'int': 2909} |
| `chromeRendererMaxPssKb` | {'int': 2909} |
| `chromeRendererPssKb` | {'int': 2909} |
| `chromeRenderers` | {'int': 2909} |
| `chromeTabs` | {'int': 2909} |
| `chromeTabsProbedProfiles` | {'int': 2909} |
| `chromeUtilityPssKb` | {'int': 2909} |
| `desktopPssKb` | {'int': 2909} |
| `hostPssKb` | {'int': 2909} |
| `initMode` | {'str': 2909} |
| `kind` | {'str': 2909} |
| `memAvailableKb` | {'int': 2909} |
| `memTotalKb` | {'int': 2909} |
| `memoryTuning` | {'bool': 2909} |
| `otherPssKb` | {'int': 2909} |
| `processes` | {'int': 2909} |
| `pssFallbackProcesses` | {'int': 2909} |
| `pssShmemKb` | {'int': 2909} |
| `shmemKb` | {'int': 2909} |
| `systemdProcesses` | {'int': 2909} |
| `systemdPssKb` | {'int': 2909} |
| `tmpfsDevShmKb` | {'int': 2909} |
| `tmpfsOtherKb` | {'int': 2909} |
| `tmpfsRunKb` | {'int': 2909} |
| `tmpfsRunUserKb` | {'int': 2909} |
| `tmpfsTailnetKb` | {'int': 2909} |
| `tmpfsTotalUsedKb` | {'int': 2909} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2909} |
| `boundedLogPssKb` | {'int': 2909} |
| `boxNodeOtherPssKb` | {'int': 2909} |
| `boxSystemPssKb` | {'int': 2909} |
| `cookiePersistPssKb` | {'int': 2909} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2909} |
| `desktopOtherPssKb` | {'int': 2909} |
| `egressTunnelPssKb` | {'int': 2909} |
| `execDaemonPrimaryPssKb` | {'int': 2909} |
| `execDaemonWindowProcesses` | {'int': 2909} |
| `execDaemonWindowPssKb` | {'int': 2909} |
| `exitWatchPssKb` | {'int': 2909} |
| `kind` | {'str': 2909} |
| `memoryTuning` | {'bool': 2909} |
| `memoryWatchPssKb` | {'int': 2909} |
| `picomPssKb` | {'int': 2909} |
| `playwrightServerPssKb` | {'int': 2909} |
| `playwrightWorkerPssKb` | {'int': 2909} |
| `sandHostPssKb` | {'int': 2909} |
| `sessionSyncPssKb` | {'int': 2909} |
| `storeFusePssKb` | {'int': 2909} |
| `supervisorPssKb` | {'int': 2909} |
| `systemdJournaldPssKb` | {'int': 2909} |
| `systemdOtherPssKb` | {'int': 2909} |
| `trustAnchorsPssKb` | {'int': 2909} |
| `uaGovernorPssKb` | {'int': 2909} |
| `unrecognizedNodeProcesses` | {'int': 2909} |
| `unrecognizedNodePssKb` | {'int': 2909} |
| `unrecognizedOtherPssKb` | {'int': 2909} |
| `webBotAuthPssKb` | {'int': 2909} |
| `websockifyPssKb` | {'int': 2909} |
| `windowRouterPssKb` | {'int': 2909} |
| `x11vncPssKb` | {'int': 2909} |
| `xfcePanelPssKb` | {'int': 2909} |
| `xfwm4PssKb` | {'int': 2909} |
| `xvfbPssKb` | {'int': 2909} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 586} |
| `kind` | {'str': 586} |
| `source` | {'str': 586} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2909 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
