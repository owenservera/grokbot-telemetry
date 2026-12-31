# sandbox_telemetry_parse — 2026-12-31 07:16:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4313840 lines=6136
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2784 |
| `process_role_sample` | 2784 |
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
| `chromeBrowserPssKb` | {'int': 2784} |
| `chromeGpuPssKb` | {'int': 2784} |
| `chromeOtherPssKb` | {'int': 2784} |
| `chromeProcesses` | {'int': 2784} |
| `chromeProfiles` | {'int': 2784} |
| `chromeRendererMaxPssKb` | {'int': 2784} |
| `chromeRendererPssKb` | {'int': 2784} |
| `chromeRenderers` | {'int': 2784} |
| `chromeTabs` | {'int': 2784} |
| `chromeTabsProbedProfiles` | {'int': 2784} |
| `chromeUtilityPssKb` | {'int': 2784} |
| `desktopPssKb` | {'int': 2784} |
| `hostPssKb` | {'int': 2784} |
| `initMode` | {'str': 2784} |
| `kind` | {'str': 2784} |
| `memAvailableKb` | {'int': 2784} |
| `memTotalKb` | {'int': 2784} |
| `memoryTuning` | {'bool': 2784} |
| `otherPssKb` | {'int': 2784} |
| `processes` | {'int': 2784} |
| `pssFallbackProcesses` | {'int': 2784} |
| `pssShmemKb` | {'int': 2784} |
| `shmemKb` | {'int': 2784} |
| `systemdProcesses` | {'int': 2784} |
| `systemdPssKb` | {'int': 2784} |
| `tmpfsDevShmKb` | {'int': 2784} |
| `tmpfsOtherKb` | {'int': 2784} |
| `tmpfsRunKb` | {'int': 2784} |
| `tmpfsRunUserKb` | {'int': 2784} |
| `tmpfsTailnetKb` | {'int': 2784} |
| `tmpfsTotalUsedKb` | {'int': 2784} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2784} |
| `boundedLogPssKb` | {'int': 2784} |
| `boxNodeOtherPssKb` | {'int': 2784} |
| `boxSystemPssKb` | {'int': 2784} |
| `cookiePersistPssKb` | {'int': 2784} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2784} |
| `desktopOtherPssKb` | {'int': 2784} |
| `egressTunnelPssKb` | {'int': 2784} |
| `execDaemonPrimaryPssKb` | {'int': 2784} |
| `execDaemonWindowProcesses` | {'int': 2784} |
| `execDaemonWindowPssKb` | {'int': 2784} |
| `exitWatchPssKb` | {'int': 2784} |
| `kind` | {'str': 2784} |
| `memoryTuning` | {'bool': 2784} |
| `memoryWatchPssKb` | {'int': 2784} |
| `picomPssKb` | {'int': 2784} |
| `playwrightServerPssKb` | {'int': 2784} |
| `playwrightWorkerPssKb` | {'int': 2784} |
| `sandHostPssKb` | {'int': 2784} |
| `sessionSyncPssKb` | {'int': 2784} |
| `storeFusePssKb` | {'int': 2784} |
| `supervisorPssKb` | {'int': 2784} |
| `systemdJournaldPssKb` | {'int': 2784} |
| `systemdOtherPssKb` | {'int': 2784} |
| `trustAnchorsPssKb` | {'int': 2784} |
| `uaGovernorPssKb` | {'int': 2784} |
| `unrecognizedNodeProcesses` | {'int': 2784} |
| `unrecognizedNodePssKb` | {'int': 2784} |
| `unrecognizedOtherPssKb` | {'int': 2784} |
| `webBotAuthPssKb` | {'int': 2784} |
| `websockifyPssKb` | {'int': 2784} |
| `windowRouterPssKb` | {'int': 2784} |
| `x11vncPssKb` | {'int': 2784} |
| `xfcePanelPssKb` | {'int': 2784} |
| `xfwm4PssKb` | {'int': 2784} |
| `xvfbPssKb` | {'int': 2784} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 556} |
| `kind` | {'str': 556} |
| `source` | {'str': 556} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2784 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
