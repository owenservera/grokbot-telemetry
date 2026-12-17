# sandbox_telemetry_parse — 2026-12-17 13:57:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4809080 lines=10443
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4689 |
| `process_role_sample` | 4689 |
| `store_fuse_start` | 1055 |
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
| `chromeBrowserPssKb` | {'int': 4689} |
| `chromeGpuPssKb` | {'int': 4689} |
| `chromeOtherPssKb` | {'int': 4689} |
| `chromeProcesses` | {'int': 4689} |
| `chromeProfiles` | {'int': 4689} |
| `chromeRendererMaxPssKb` | {'int': 4689} |
| `chromeRendererPssKb` | {'int': 4689} |
| `chromeRenderers` | {'int': 4689} |
| `chromeTabs` | {'int': 4689} |
| `chromeTabsProbedProfiles` | {'int': 4689} |
| `chromeUtilityPssKb` | {'int': 4689} |
| `desktopPssKb` | {'int': 4689} |
| `hostPssKb` | {'int': 4689} |
| `kind` | {'str': 4689} |
| `memAvailableKb` | {'int': 4689} |
| `memTotalKb` | {'int': 4689} |
| `otherPssKb` | {'int': 4689} |
| `processes` | {'int': 4689} |
| `pssFallbackProcesses` | {'int': 4689} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4689} |
| `boundedLogPssKb` | {'int': 4689} |
| `boxNodeOtherPssKb` | {'int': 4689} |
| `cookiePersistPssKb` | {'int': 4689} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4689} |
| `execDaemonWindowProcesses` | {'int': 4689} |
| `execDaemonWindowPssKb` | {'int': 4689} |
| `kind` | {'str': 4689} |
| `playwrightServerPssKb` | {'int': 4689} |
| `playwrightWorkerPssKb` | {'int': 4689} |
| `sandHostPssKb` | {'int': 4689} |
| `sessionSyncPssKb` | {'int': 4689} |
| `supervisorPssKb` | {'int': 4689} |
| `uaGovernorPssKb` | {'int': 4689} |
| `unrecognizedNodeProcesses` | {'int': 4689} |
| `unrecognizedNodePssKb` | {'int': 4689} |
| `webBotAuthPssKb` | {'int': 4689} |
| `windowRouterPssKb` | {'int': 4689} |
| `xfcePanelPssKb` | {'int': 4689} |
| `xvfbPssKb` | {'int': 4689} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1055} |
| `kind` | {'str': 1055} |
| `source` | {'str': 1055} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4689 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
