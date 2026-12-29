# sandbox_telemetry_parse — 2026-12-29 18:27:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1882794 lines=2681
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1215 |
| `process_role_sample` | 1215 |
| `store_fuse_start` | 243 |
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
| `chromeBrowserPssKb` | {'int': 1215} |
| `chromeGpuPssKb` | {'int': 1215} |
| `chromeOtherPssKb` | {'int': 1215} |
| `chromeProcesses` | {'int': 1215} |
| `chromeProfiles` | {'int': 1215} |
| `chromeRendererMaxPssKb` | {'int': 1215} |
| `chromeRendererPssKb` | {'int': 1215} |
| `chromeRenderers` | {'int': 1215} |
| `chromeTabs` | {'int': 1215} |
| `chromeTabsProbedProfiles` | {'int': 1215} |
| `chromeUtilityPssKb` | {'int': 1215} |
| `desktopPssKb` | {'int': 1215} |
| `hostPssKb` | {'int': 1215} |
| `initMode` | {'str': 1215} |
| `kind` | {'str': 1215} |
| `memAvailableKb` | {'int': 1215} |
| `memTotalKb` | {'int': 1215} |
| `memoryTuning` | {'bool': 1215} |
| `otherPssKb` | {'int': 1215} |
| `processes` | {'int': 1215} |
| `pssFallbackProcesses` | {'int': 1215} |
| `pssShmemKb` | {'int': 1215} |
| `shmemKb` | {'int': 1215} |
| `systemdProcesses` | {'int': 1215} |
| `systemdPssKb` | {'int': 1215} |
| `tmpfsDevShmKb` | {'int': 1215} |
| `tmpfsOtherKb` | {'int': 1215} |
| `tmpfsRunKb` | {'int': 1215} |
| `tmpfsRunUserKb` | {'int': 1215} |
| `tmpfsTailnetKb` | {'int': 1215} |
| `tmpfsTotalUsedKb` | {'int': 1215} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1215} |
| `boundedLogPssKb` | {'int': 1215} |
| `boxNodeOtherPssKb` | {'int': 1215} |
| `boxSystemPssKb` | {'int': 1215} |
| `cookiePersistPssKb` | {'int': 1215} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1215} |
| `desktopOtherPssKb` | {'int': 1215} |
| `egressTunnelPssKb` | {'int': 1215} |
| `execDaemonPrimaryPssKb` | {'int': 1215} |
| `execDaemonWindowProcesses` | {'int': 1215} |
| `execDaemonWindowPssKb` | {'int': 1215} |
| `exitWatchPssKb` | {'int': 1215} |
| `kind` | {'str': 1215} |
| `memoryTuning` | {'bool': 1215} |
| `memoryWatchPssKb` | {'int': 1215} |
| `picomPssKb` | {'int': 1215} |
| `playwrightServerPssKb` | {'int': 1215} |
| `playwrightWorkerPssKb` | {'int': 1215} |
| `sandHostPssKb` | {'int': 1215} |
| `sessionSyncPssKb` | {'int': 1215} |
| `storeFusePssKb` | {'int': 1215} |
| `supervisorPssKb` | {'int': 1215} |
| `systemdJournaldPssKb` | {'int': 1215} |
| `systemdOtherPssKb` | {'int': 1215} |
| `trustAnchorsPssKb` | {'int': 1215} |
| `uaGovernorPssKb` | {'int': 1215} |
| `unrecognizedNodeProcesses` | {'int': 1215} |
| `unrecognizedNodePssKb` | {'int': 1215} |
| `unrecognizedOtherPssKb` | {'int': 1215} |
| `webBotAuthPssKb` | {'int': 1215} |
| `websockifyPssKb` | {'int': 1215} |
| `windowRouterPssKb` | {'int': 1215} |
| `x11vncPssKb` | {'int': 1215} |
| `xfcePanelPssKb` | {'int': 1215} |
| `xfwm4PssKb` | {'int': 1215} |
| `xvfbPssKb` | {'int': 1215} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 243} |
| `kind` | {'str': 243} |
| `source` | {'str': 243} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1215 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
