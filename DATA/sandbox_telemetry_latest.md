# sandbox_telemetry_parse — 2026-12-29 06:51:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1124121 lines=1605
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 725 |
| `process_role_sample` | 725 |
| `store_fuse_start` | 147 |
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
| `chromeBrowserPssKb` | {'int': 725} |
| `chromeGpuPssKb` | {'int': 725} |
| `chromeOtherPssKb` | {'int': 725} |
| `chromeProcesses` | {'int': 725} |
| `chromeProfiles` | {'int': 725} |
| `chromeRendererMaxPssKb` | {'int': 725} |
| `chromeRendererPssKb` | {'int': 725} |
| `chromeRenderers` | {'int': 725} |
| `chromeTabs` | {'int': 725} |
| `chromeTabsProbedProfiles` | {'int': 725} |
| `chromeUtilityPssKb` | {'int': 725} |
| `desktopPssKb` | {'int': 725} |
| `hostPssKb` | {'int': 725} |
| `initMode` | {'str': 725} |
| `kind` | {'str': 725} |
| `memAvailableKb` | {'int': 725} |
| `memTotalKb` | {'int': 725} |
| `memoryTuning` | {'bool': 725} |
| `otherPssKb` | {'int': 725} |
| `processes` | {'int': 725} |
| `pssFallbackProcesses` | {'int': 725} |
| `pssShmemKb` | {'int': 725} |
| `shmemKb` | {'int': 725} |
| `systemdProcesses` | {'int': 725} |
| `systemdPssKb` | {'int': 725} |
| `tmpfsDevShmKb` | {'int': 725} |
| `tmpfsOtherKb` | {'int': 725} |
| `tmpfsRunKb` | {'int': 725} |
| `tmpfsRunUserKb` | {'int': 725} |
| `tmpfsTailnetKb` | {'int': 725} |
| `tmpfsTotalUsedKb` | {'int': 725} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 725} |
| `boundedLogPssKb` | {'int': 725} |
| `boxNodeOtherPssKb` | {'int': 725} |
| `boxSystemPssKb` | {'int': 725} |
| `cookiePersistPssKb` | {'int': 725} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 725} |
| `desktopOtherPssKb` | {'int': 725} |
| `egressTunnelPssKb` | {'int': 725} |
| `execDaemonPrimaryPssKb` | {'int': 725} |
| `execDaemonWindowProcesses` | {'int': 725} |
| `execDaemonWindowPssKb` | {'int': 725} |
| `exitWatchPssKb` | {'int': 725} |
| `kind` | {'str': 725} |
| `memoryTuning` | {'bool': 725} |
| `memoryWatchPssKb` | {'int': 725} |
| `picomPssKb` | {'int': 725} |
| `playwrightServerPssKb` | {'int': 725} |
| `playwrightWorkerPssKb` | {'int': 725} |
| `sandHostPssKb` | {'int': 725} |
| `sessionSyncPssKb` | {'int': 725} |
| `storeFusePssKb` | {'int': 725} |
| `supervisorPssKb` | {'int': 725} |
| `systemdJournaldPssKb` | {'int': 725} |
| `systemdOtherPssKb` | {'int': 725} |
| `trustAnchorsPssKb` | {'int': 725} |
| `uaGovernorPssKb` | {'int': 725} |
| `unrecognizedNodeProcesses` | {'int': 725} |
| `unrecognizedNodePssKb` | {'int': 725} |
| `unrecognizedOtherPssKb` | {'int': 725} |
| `webBotAuthPssKb` | {'int': 725} |
| `websockifyPssKb` | {'int': 725} |
| `windowRouterPssKb` | {'int': 725} |
| `x11vncPssKb` | {'int': 725} |
| `xfcePanelPssKb` | {'int': 725} |
| `xfwm4PssKb` | {'int': 725} |
| `xvfbPssKb` | {'int': 725} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 147} |
| `kind` | {'str': 147} |
| `source` | {'str': 147} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=725 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
