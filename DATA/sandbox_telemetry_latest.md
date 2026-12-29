# sandbox_telemetry_parse — 2026-12-29 23:42:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2238720 lines=3181
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1445 |
| `process_role_sample` | 1445 |
| `store_fuse_start` | 283 |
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
| `chromeBrowserPssKb` | {'int': 1445} |
| `chromeGpuPssKb` | {'int': 1445} |
| `chromeOtherPssKb` | {'int': 1445} |
| `chromeProcesses` | {'int': 1445} |
| `chromeProfiles` | {'int': 1445} |
| `chromeRendererMaxPssKb` | {'int': 1445} |
| `chromeRendererPssKb` | {'int': 1445} |
| `chromeRenderers` | {'int': 1445} |
| `chromeTabs` | {'int': 1445} |
| `chromeTabsProbedProfiles` | {'int': 1445} |
| `chromeUtilityPssKb` | {'int': 1445} |
| `desktopPssKb` | {'int': 1445} |
| `hostPssKb` | {'int': 1445} |
| `initMode` | {'str': 1445} |
| `kind` | {'str': 1445} |
| `memAvailableKb` | {'int': 1445} |
| `memTotalKb` | {'int': 1445} |
| `memoryTuning` | {'bool': 1445} |
| `otherPssKb` | {'int': 1445} |
| `processes` | {'int': 1445} |
| `pssFallbackProcesses` | {'int': 1445} |
| `pssShmemKb` | {'int': 1445} |
| `shmemKb` | {'int': 1445} |
| `systemdProcesses` | {'int': 1445} |
| `systemdPssKb` | {'int': 1445} |
| `tmpfsDevShmKb` | {'int': 1445} |
| `tmpfsOtherKb` | {'int': 1445} |
| `tmpfsRunKb` | {'int': 1445} |
| `tmpfsRunUserKb` | {'int': 1445} |
| `tmpfsTailnetKb` | {'int': 1445} |
| `tmpfsTotalUsedKb` | {'int': 1445} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1445} |
| `boundedLogPssKb` | {'int': 1445} |
| `boxNodeOtherPssKb` | {'int': 1445} |
| `boxSystemPssKb` | {'int': 1445} |
| `cookiePersistPssKb` | {'int': 1445} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1445} |
| `desktopOtherPssKb` | {'int': 1445} |
| `egressTunnelPssKb` | {'int': 1445} |
| `execDaemonPrimaryPssKb` | {'int': 1445} |
| `execDaemonWindowProcesses` | {'int': 1445} |
| `execDaemonWindowPssKb` | {'int': 1445} |
| `exitWatchPssKb` | {'int': 1445} |
| `kind` | {'str': 1445} |
| `memoryTuning` | {'bool': 1445} |
| `memoryWatchPssKb` | {'int': 1445} |
| `picomPssKb` | {'int': 1445} |
| `playwrightServerPssKb` | {'int': 1445} |
| `playwrightWorkerPssKb` | {'int': 1445} |
| `sandHostPssKb` | {'int': 1445} |
| `sessionSyncPssKb` | {'int': 1445} |
| `storeFusePssKb` | {'int': 1445} |
| `supervisorPssKb` | {'int': 1445} |
| `systemdJournaldPssKb` | {'int': 1445} |
| `systemdOtherPssKb` | {'int': 1445} |
| `trustAnchorsPssKb` | {'int': 1445} |
| `uaGovernorPssKb` | {'int': 1445} |
| `unrecognizedNodeProcesses` | {'int': 1445} |
| `unrecognizedNodePssKb` | {'int': 1445} |
| `unrecognizedOtherPssKb` | {'int': 1445} |
| `webBotAuthPssKb` | {'int': 1445} |
| `websockifyPssKb` | {'int': 1445} |
| `windowRouterPssKb` | {'int': 1445} |
| `x11vncPssKb` | {'int': 1445} |
| `xfcePanelPssKb` | {'int': 1445} |
| `xfwm4PssKb` | {'int': 1445} |
| `xvfbPssKb` | {'int': 1445} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 283} |
| `kind` | {'str': 283} |
| `source` | {'str': 283} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1445 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
