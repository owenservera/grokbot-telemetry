# sandbox_telemetry_parse — 2026-12-16 18:38:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3906576 lines=8514
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3809 |
| `process_role_sample` | 3809 |
| `store_fuse_start` | 886 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 3809} |
| `chromeGpuPssKb` | {'int': 3809} |
| `chromeOtherPssKb` | {'int': 3809} |
| `chromeProcesses` | {'int': 3809} |
| `chromeProfiles` | {'int': 3809} |
| `chromeRendererMaxPssKb` | {'int': 3809} |
| `chromeRendererPssKb` | {'int': 3809} |
| `chromeRenderers` | {'int': 3809} |
| `chromeTabs` | {'int': 3809} |
| `chromeTabsProbedProfiles` | {'int': 3809} |
| `chromeUtilityPssKb` | {'int': 3809} |
| `desktopPssKb` | {'int': 3809} |
| `hostPssKb` | {'int': 3809} |
| `kind` | {'str': 3809} |
| `memAvailableKb` | {'int': 3809} |
| `memTotalKb` | {'int': 3809} |
| `otherPssKb` | {'int': 3809} |
| `processes` | {'int': 3809} |
| `pssFallbackProcesses` | {'int': 3809} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3809} |
| `boundedLogPssKb` | {'int': 3809} |
| `boxNodeOtherPssKb` | {'int': 3809} |
| `cookiePersistPssKb` | {'int': 3809} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3809} |
| `execDaemonWindowProcesses` | {'int': 3809} |
| `execDaemonWindowPssKb` | {'int': 3809} |
| `kind` | {'str': 3809} |
| `playwrightServerPssKb` | {'int': 3809} |
| `playwrightWorkerPssKb` | {'int': 3809} |
| `sandHostPssKb` | {'int': 3809} |
| `sessionSyncPssKb` | {'int': 3809} |
| `supervisorPssKb` | {'int': 3809} |
| `uaGovernorPssKb` | {'int': 3809} |
| `unrecognizedNodeProcesses` | {'int': 3809} |
| `unrecognizedNodePssKb` | {'int': 3809} |
| `webBotAuthPssKb` | {'int': 3809} |
| `windowRouterPssKb` | {'int': 3809} |
| `xfcePanelPssKb` | {'int': 3809} |
| `xvfbPssKb` | {'int': 3809} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 886} |
| `kind` | {'str': 886} |
| `source` | {'str': 886} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3809 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
