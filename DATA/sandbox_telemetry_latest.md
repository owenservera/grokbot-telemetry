# sandbox_telemetry_parse — 2027-01-01 02:52:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5560237 lines=7936
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3587 |
| `process_role_sample` | 3587 |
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
| `chromeBrowserPssKb` | {'int': 3587} |
| `chromeGpuPssKb` | {'int': 3587} |
| `chromeOtherPssKb` | {'int': 3587} |
| `chromeProcesses` | {'int': 3587} |
| `chromeProfiles` | {'int': 3587} |
| `chromeRendererMaxPssKb` | {'int': 3587} |
| `chromeRendererPssKb` | {'int': 3587} |
| `chromeRenderers` | {'int': 3587} |
| `chromeTabs` | {'int': 3587} |
| `chromeTabsProbedProfiles` | {'int': 3587} |
| `chromeUtilityPssKb` | {'int': 3587} |
| `desktopPssKb` | {'int': 3587} |
| `hostPssKb` | {'int': 3587} |
| `initMode` | {'str': 3587} |
| `kind` | {'str': 3587} |
| `memAvailableKb` | {'int': 3587} |
| `memTotalKb` | {'int': 3587} |
| `memoryTuning` | {'bool': 3587} |
| `otherPssKb` | {'int': 3587} |
| `processes` | {'int': 3587} |
| `pssFallbackProcesses` | {'int': 3587} |
| `pssShmemKb` | {'int': 3587} |
| `shmemKb` | {'int': 3587} |
| `systemdProcesses` | {'int': 3587} |
| `systemdPssKb` | {'int': 3587} |
| `tmpfsDevShmKb` | {'int': 3587} |
| `tmpfsOtherKb` | {'int': 3587} |
| `tmpfsRunKb` | {'int': 3587} |
| `tmpfsRunUserKb` | {'int': 3587} |
| `tmpfsTailnetKb` | {'int': 3587} |
| `tmpfsTotalUsedKb` | {'int': 3587} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3587} |
| `boundedLogPssKb` | {'int': 3587} |
| `boxNodeOtherPssKb` | {'int': 3587} |
| `boxSystemPssKb` | {'int': 3587} |
| `cookiePersistPssKb` | {'int': 3587} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3587} |
| `desktopOtherPssKb` | {'int': 3587} |
| `egressTunnelPssKb` | {'int': 3587} |
| `execDaemonPrimaryPssKb` | {'int': 3587} |
| `execDaemonWindowProcesses` | {'int': 3587} |
| `execDaemonWindowPssKb` | {'int': 3587} |
| `exitWatchPssKb` | {'int': 3587} |
| `kind` | {'str': 3587} |
| `memoryTuning` | {'bool': 3587} |
| `memoryWatchPssKb` | {'int': 3587} |
| `picomPssKb` | {'int': 3587} |
| `playwrightServerPssKb` | {'int': 3587} |
| `playwrightWorkerPssKb` | {'int': 3587} |
| `sandHostPssKb` | {'int': 3587} |
| `sessionSyncPssKb` | {'int': 3587} |
| `storeFusePssKb` | {'int': 3587} |
| `supervisorPssKb` | {'int': 3587} |
| `systemdJournaldPssKb` | {'int': 3587} |
| `systemdOtherPssKb` | {'int': 3587} |
| `trustAnchorsPssKb` | {'int': 3587} |
| `uaGovernorPssKb` | {'int': 3587} |
| `unrecognizedNodeProcesses` | {'int': 3587} |
| `unrecognizedNodePssKb` | {'int': 3587} |
| `unrecognizedOtherPssKb` | {'int': 3587} |
| `webBotAuthPssKb` | {'int': 3587} |
| `websockifyPssKb` | {'int': 3587} |
| `windowRouterPssKb` | {'int': 3587} |
| `x11vncPssKb` | {'int': 3587} |
| `xfcePanelPssKb` | {'int': 3587} |
| `xfwm4PssKb` | {'int': 3587} |
| `xvfbPssKb` | {'int': 3587} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 750} |
| `kind` | {'str': 750} |
| `source` | {'str': 750} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3587 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
