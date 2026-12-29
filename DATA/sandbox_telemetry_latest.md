# sandbox_telemetry_parse — 2026-12-29 17:46:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1831693 lines=2609
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1182 |
| `process_role_sample` | 1182 |
| `store_fuse_start` | 237 |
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
| `chromeBrowserPssKb` | {'int': 1182} |
| `chromeGpuPssKb` | {'int': 1182} |
| `chromeOtherPssKb` | {'int': 1182} |
| `chromeProcesses` | {'int': 1182} |
| `chromeProfiles` | {'int': 1182} |
| `chromeRendererMaxPssKb` | {'int': 1182} |
| `chromeRendererPssKb` | {'int': 1182} |
| `chromeRenderers` | {'int': 1182} |
| `chromeTabs` | {'int': 1182} |
| `chromeTabsProbedProfiles` | {'int': 1182} |
| `chromeUtilityPssKb` | {'int': 1182} |
| `desktopPssKb` | {'int': 1182} |
| `hostPssKb` | {'int': 1182} |
| `initMode` | {'str': 1182} |
| `kind` | {'str': 1182} |
| `memAvailableKb` | {'int': 1182} |
| `memTotalKb` | {'int': 1182} |
| `memoryTuning` | {'bool': 1182} |
| `otherPssKb` | {'int': 1182} |
| `processes` | {'int': 1182} |
| `pssFallbackProcesses` | {'int': 1182} |
| `pssShmemKb` | {'int': 1182} |
| `shmemKb` | {'int': 1182} |
| `systemdProcesses` | {'int': 1182} |
| `systemdPssKb` | {'int': 1182} |
| `tmpfsDevShmKb` | {'int': 1182} |
| `tmpfsOtherKb` | {'int': 1182} |
| `tmpfsRunKb` | {'int': 1182} |
| `tmpfsRunUserKb` | {'int': 1182} |
| `tmpfsTailnetKb` | {'int': 1182} |
| `tmpfsTotalUsedKb` | {'int': 1182} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1182} |
| `boundedLogPssKb` | {'int': 1182} |
| `boxNodeOtherPssKb` | {'int': 1182} |
| `boxSystemPssKb` | {'int': 1182} |
| `cookiePersistPssKb` | {'int': 1182} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1182} |
| `desktopOtherPssKb` | {'int': 1182} |
| `egressTunnelPssKb` | {'int': 1182} |
| `execDaemonPrimaryPssKb` | {'int': 1182} |
| `execDaemonWindowProcesses` | {'int': 1182} |
| `execDaemonWindowPssKb` | {'int': 1182} |
| `exitWatchPssKb` | {'int': 1182} |
| `kind` | {'str': 1182} |
| `memoryTuning` | {'bool': 1182} |
| `memoryWatchPssKb` | {'int': 1182} |
| `picomPssKb` | {'int': 1182} |
| `playwrightServerPssKb` | {'int': 1182} |
| `playwrightWorkerPssKb` | {'int': 1182} |
| `sandHostPssKb` | {'int': 1182} |
| `sessionSyncPssKb` | {'int': 1182} |
| `storeFusePssKb` | {'int': 1182} |
| `supervisorPssKb` | {'int': 1182} |
| `systemdJournaldPssKb` | {'int': 1182} |
| `systemdOtherPssKb` | {'int': 1182} |
| `trustAnchorsPssKb` | {'int': 1182} |
| `uaGovernorPssKb` | {'int': 1182} |
| `unrecognizedNodeProcesses` | {'int': 1182} |
| `unrecognizedNodePssKb` | {'int': 1182} |
| `unrecognizedOtherPssKb` | {'int': 1182} |
| `webBotAuthPssKb` | {'int': 1182} |
| `websockifyPssKb` | {'int': 1182} |
| `windowRouterPssKb` | {'int': 1182} |
| `x11vncPssKb` | {'int': 1182} |
| `xfcePanelPssKb` | {'int': 1182} |
| `xfwm4PssKb` | {'int': 1182} |
| `xvfbPssKb` | {'int': 1182} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 237} |
| `kind` | {'str': 237} |
| `source` | {'str': 237} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1182 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
