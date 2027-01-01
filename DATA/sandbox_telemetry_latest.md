# sandbox_telemetry_parse — 2027-01-01 02:53:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5561771 lines=7938
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3588 |
| `process_role_sample` | 3588 |
| `store_fuse_start` | 750 |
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
| `chromeBrowserPssKb` | {'int': 3588} |
| `chromeGpuPssKb` | {'int': 3588} |
| `chromeOtherPssKb` | {'int': 3588} |
| `chromeProcesses` | {'int': 3588} |
| `chromeProfiles` | {'int': 3588} |
| `chromeRendererMaxPssKb` | {'int': 3588} |
| `chromeRendererPssKb` | {'int': 3588} |
| `chromeRenderers` | {'int': 3588} |
| `chromeTabs` | {'int': 3588} |
| `chromeTabsProbedProfiles` | {'int': 3588} |
| `chromeUtilityPssKb` | {'int': 3588} |
| `desktopPssKb` | {'int': 3588} |
| `hostPssKb` | {'int': 3588} |
| `initMode` | {'str': 3588} |
| `kind` | {'str': 3588} |
| `memAvailableKb` | {'int': 3588} |
| `memTotalKb` | {'int': 3588} |
| `memoryTuning` | {'bool': 3588} |
| `otherPssKb` | {'int': 3588} |
| `processes` | {'int': 3588} |
| `pssFallbackProcesses` | {'int': 3588} |
| `pssShmemKb` | {'int': 3588} |
| `shmemKb` | {'int': 3588} |
| `systemdProcesses` | {'int': 3588} |
| `systemdPssKb` | {'int': 3588} |
| `tmpfsDevShmKb` | {'int': 3588} |
| `tmpfsOtherKb` | {'int': 3588} |
| `tmpfsRunKb` | {'int': 3588} |
| `tmpfsRunUserKb` | {'int': 3588} |
| `tmpfsTailnetKb` | {'int': 3588} |
| `tmpfsTotalUsedKb` | {'int': 3588} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3588} |
| `boundedLogPssKb` | {'int': 3588} |
| `boxNodeOtherPssKb` | {'int': 3588} |
| `boxSystemPssKb` | {'int': 3588} |
| `cookiePersistPssKb` | {'int': 3588} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3588} |
| `desktopOtherPssKb` | {'int': 3588} |
| `egressTunnelPssKb` | {'int': 3588} |
| `execDaemonPrimaryPssKb` | {'int': 3588} |
| `execDaemonWindowProcesses` | {'int': 3588} |
| `execDaemonWindowPssKb` | {'int': 3588} |
| `exitWatchPssKb` | {'int': 3588} |
| `kind` | {'str': 3588} |
| `memoryTuning` | {'bool': 3588} |
| `memoryWatchPssKb` | {'int': 3588} |
| `picomPssKb` | {'int': 3588} |
| `playwrightServerPssKb` | {'int': 3588} |
| `playwrightWorkerPssKb` | {'int': 3588} |
| `sandHostPssKb` | {'int': 3588} |
| `sessionSyncPssKb` | {'int': 3588} |
| `storeFusePssKb` | {'int': 3588} |
| `supervisorPssKb` | {'int': 3588} |
| `systemdJournaldPssKb` | {'int': 3588} |
| `systemdOtherPssKb` | {'int': 3588} |
| `trustAnchorsPssKb` | {'int': 3588} |
| `uaGovernorPssKb` | {'int': 3588} |
| `unrecognizedNodeProcesses` | {'int': 3588} |
| `unrecognizedNodePssKb` | {'int': 3588} |
| `unrecognizedOtherPssKb` | {'int': 3588} |
| `webBotAuthPssKb` | {'int': 3588} |
| `websockifyPssKb` | {'int': 3588} |
| `windowRouterPssKb` | {'int': 3588} |
| `x11vncPssKb` | {'int': 3588} |
| `xfcePanelPssKb` | {'int': 3588} |
| `xfwm4PssKb` | {'int': 3588} |
| `xvfbPssKb` | {'int': 3588} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 750} |
| `kind` | {'str': 750} |
| `source` | {'str': 750} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3588 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
