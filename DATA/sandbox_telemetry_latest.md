# sandbox_telemetry_parse — 2026-12-22 03:20:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7184714 lines=15580
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7011 |
| `process_role_sample` | 7011 |
| `store_fuse_start` | 1546 |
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
| `chromeBrowserPssKb` | {'int': 7011} |
| `chromeGpuPssKb` | {'int': 7011} |
| `chromeOtherPssKb` | {'int': 7011} |
| `chromeProcesses` | {'int': 7011} |
| `chromeProfiles` | {'int': 7011} |
| `chromeRendererMaxPssKb` | {'int': 7011} |
| `chromeRendererPssKb` | {'int': 7011} |
| `chromeRenderers` | {'int': 7011} |
| `chromeTabs` | {'int': 7011} |
| `chromeTabsProbedProfiles` | {'int': 7011} |
| `chromeUtilityPssKb` | {'int': 7011} |
| `desktopPssKb` | {'int': 7011} |
| `hostPssKb` | {'int': 7011} |
| `kind` | {'str': 7011} |
| `memAvailableKb` | {'int': 7011} |
| `memTotalKb` | {'int': 7011} |
| `otherPssKb` | {'int': 7011} |
| `processes` | {'int': 7011} |
| `pssFallbackProcesses` | {'int': 7011} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7011} |
| `boundedLogPssKb` | {'int': 7011} |
| `boxNodeOtherPssKb` | {'int': 7011} |
| `cookiePersistPssKb` | {'int': 7011} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7011} |
| `execDaemonWindowProcesses` | {'int': 7011} |
| `execDaemonWindowPssKb` | {'int': 7011} |
| `kind` | {'str': 7011} |
| `playwrightServerPssKb` | {'int': 7011} |
| `playwrightWorkerPssKb` | {'int': 7011} |
| `sandHostPssKb` | {'int': 7011} |
| `sessionSyncPssKb` | {'int': 7011} |
| `supervisorPssKb` | {'int': 7011} |
| `uaGovernorPssKb` | {'int': 7011} |
| `unrecognizedNodeProcesses` | {'int': 7011} |
| `unrecognizedNodePssKb` | {'int': 7011} |
| `webBotAuthPssKb` | {'int': 7011} |
| `windowRouterPssKb` | {'int': 7011} |
| `xfcePanelPssKb` | {'int': 7011} |
| `xvfbPssKb` | {'int': 7011} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1546} |
| `kind` | {'str': 1546} |
| `source` | {'str': 1546} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7011 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
