# sandbox_telemetry_parse — 2026-12-31 05:52:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4221113 lines=6007
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2724 |
| `process_role_sample` | 2724 |
| `store_fuse_start` | 547 |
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
| `chromeBrowserPssKb` | {'int': 2724} |
| `chromeGpuPssKb` | {'int': 2724} |
| `chromeOtherPssKb` | {'int': 2724} |
| `chromeProcesses` | {'int': 2724} |
| `chromeProfiles` | {'int': 2724} |
| `chromeRendererMaxPssKb` | {'int': 2724} |
| `chromeRendererPssKb` | {'int': 2724} |
| `chromeRenderers` | {'int': 2724} |
| `chromeTabs` | {'int': 2724} |
| `chromeTabsProbedProfiles` | {'int': 2724} |
| `chromeUtilityPssKb` | {'int': 2724} |
| `desktopPssKb` | {'int': 2724} |
| `hostPssKb` | {'int': 2724} |
| `initMode` | {'str': 2724} |
| `kind` | {'str': 2724} |
| `memAvailableKb` | {'int': 2724} |
| `memTotalKb` | {'int': 2724} |
| `memoryTuning` | {'bool': 2724} |
| `otherPssKb` | {'int': 2724} |
| `processes` | {'int': 2724} |
| `pssFallbackProcesses` | {'int': 2724} |
| `pssShmemKb` | {'int': 2724} |
| `shmemKb` | {'int': 2724} |
| `systemdProcesses` | {'int': 2724} |
| `systemdPssKb` | {'int': 2724} |
| `tmpfsDevShmKb` | {'int': 2724} |
| `tmpfsOtherKb` | {'int': 2724} |
| `tmpfsRunKb` | {'int': 2724} |
| `tmpfsRunUserKb` | {'int': 2724} |
| `tmpfsTailnetKb` | {'int': 2724} |
| `tmpfsTotalUsedKb` | {'int': 2724} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2724} |
| `boundedLogPssKb` | {'int': 2724} |
| `boxNodeOtherPssKb` | {'int': 2724} |
| `boxSystemPssKb` | {'int': 2724} |
| `cookiePersistPssKb` | {'int': 2724} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2724} |
| `desktopOtherPssKb` | {'int': 2724} |
| `egressTunnelPssKb` | {'int': 2724} |
| `execDaemonPrimaryPssKb` | {'int': 2724} |
| `execDaemonWindowProcesses` | {'int': 2724} |
| `execDaemonWindowPssKb` | {'int': 2724} |
| `exitWatchPssKb` | {'int': 2724} |
| `kind` | {'str': 2724} |
| `memoryTuning` | {'bool': 2724} |
| `memoryWatchPssKb` | {'int': 2724} |
| `picomPssKb` | {'int': 2724} |
| `playwrightServerPssKb` | {'int': 2724} |
| `playwrightWorkerPssKb` | {'int': 2724} |
| `sandHostPssKb` | {'int': 2724} |
| `sessionSyncPssKb` | {'int': 2724} |
| `storeFusePssKb` | {'int': 2724} |
| `supervisorPssKb` | {'int': 2724} |
| `systemdJournaldPssKb` | {'int': 2724} |
| `systemdOtherPssKb` | {'int': 2724} |
| `trustAnchorsPssKb` | {'int': 2724} |
| `uaGovernorPssKb` | {'int': 2724} |
| `unrecognizedNodeProcesses` | {'int': 2724} |
| `unrecognizedNodePssKb` | {'int': 2724} |
| `unrecognizedOtherPssKb` | {'int': 2724} |
| `webBotAuthPssKb` | {'int': 2724} |
| `websockifyPssKb` | {'int': 2724} |
| `windowRouterPssKb` | {'int': 2724} |
| `x11vncPssKb` | {'int': 2724} |
| `xfcePanelPssKb` | {'int': 2724} |
| `xfwm4PssKb` | {'int': 2724} |
| `xvfbPssKb` | {'int': 2724} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 547} |
| `kind` | {'str': 547} |
| `source` | {'str': 547} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2724 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
