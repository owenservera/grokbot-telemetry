# sandbox_telemetry_parse — 2026-12-16 15:23:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3756258 lines=8198
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3662 |
| `process_role_sample` | 3662 |
| `store_fuse_start` | 864 |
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
| `chromeBrowserPssKb` | {'int': 3662} |
| `chromeGpuPssKb` | {'int': 3662} |
| `chromeOtherPssKb` | {'int': 3662} |
| `chromeProcesses` | {'int': 3662} |
| `chromeProfiles` | {'int': 3662} |
| `chromeRendererMaxPssKb` | {'int': 3662} |
| `chromeRendererPssKb` | {'int': 3662} |
| `chromeRenderers` | {'int': 3662} |
| `chromeTabs` | {'int': 3662} |
| `chromeTabsProbedProfiles` | {'int': 3662} |
| `chromeUtilityPssKb` | {'int': 3662} |
| `desktopPssKb` | {'int': 3662} |
| `hostPssKb` | {'int': 3662} |
| `kind` | {'str': 3662} |
| `memAvailableKb` | {'int': 3662} |
| `memTotalKb` | {'int': 3662} |
| `otherPssKb` | {'int': 3662} |
| `processes` | {'int': 3662} |
| `pssFallbackProcesses` | {'int': 3662} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3662} |
| `boundedLogPssKb` | {'int': 3662} |
| `boxNodeOtherPssKb` | {'int': 3662} |
| `cookiePersistPssKb` | {'int': 3662} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3662} |
| `execDaemonWindowProcesses` | {'int': 3662} |
| `execDaemonWindowPssKb` | {'int': 3662} |
| `kind` | {'str': 3662} |
| `playwrightServerPssKb` | {'int': 3662} |
| `playwrightWorkerPssKb` | {'int': 3662} |
| `sandHostPssKb` | {'int': 3662} |
| `sessionSyncPssKb` | {'int': 3662} |
| `supervisorPssKb` | {'int': 3662} |
| `uaGovernorPssKb` | {'int': 3662} |
| `unrecognizedNodeProcesses` | {'int': 3662} |
| `unrecognizedNodePssKb` | {'int': 3662} |
| `webBotAuthPssKb` | {'int': 3662} |
| `windowRouterPssKb` | {'int': 3662} |
| `xfcePanelPssKb` | {'int': 3662} |
| `xvfbPssKb` | {'int': 3662} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 864} |
| `kind` | {'str': 864} |
| `source` | {'str': 864} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3662 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
