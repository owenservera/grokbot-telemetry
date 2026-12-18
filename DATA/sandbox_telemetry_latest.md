# sandbox_telemetry_parse — 2026-12-18 12:22:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5795195 lines=12568
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5652 |
| `process_role_sample` | 5652 |
| `store_fuse_start` | 1254 |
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
| `chromeBrowserPssKb` | {'int': 5652} |
| `chromeGpuPssKb` | {'int': 5652} |
| `chromeOtherPssKb` | {'int': 5652} |
| `chromeProcesses` | {'int': 5652} |
| `chromeProfiles` | {'int': 5652} |
| `chromeRendererMaxPssKb` | {'int': 5652} |
| `chromeRendererPssKb` | {'int': 5652} |
| `chromeRenderers` | {'int': 5652} |
| `chromeTabs` | {'int': 5652} |
| `chromeTabsProbedProfiles` | {'int': 5652} |
| `chromeUtilityPssKb` | {'int': 5652} |
| `desktopPssKb` | {'int': 5652} |
| `hostPssKb` | {'int': 5652} |
| `kind` | {'str': 5652} |
| `memAvailableKb` | {'int': 5652} |
| `memTotalKb` | {'int': 5652} |
| `otherPssKb` | {'int': 5652} |
| `processes` | {'int': 5652} |
| `pssFallbackProcesses` | {'int': 5652} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5652} |
| `boundedLogPssKb` | {'int': 5652} |
| `boxNodeOtherPssKb` | {'int': 5652} |
| `cookiePersistPssKb` | {'int': 5652} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5652} |
| `execDaemonWindowProcesses` | {'int': 5652} |
| `execDaemonWindowPssKb` | {'int': 5652} |
| `kind` | {'str': 5652} |
| `playwrightServerPssKb` | {'int': 5652} |
| `playwrightWorkerPssKb` | {'int': 5652} |
| `sandHostPssKb` | {'int': 5652} |
| `sessionSyncPssKb` | {'int': 5652} |
| `supervisorPssKb` | {'int': 5652} |
| `uaGovernorPssKb` | {'int': 5652} |
| `unrecognizedNodeProcesses` | {'int': 5652} |
| `unrecognizedNodePssKb` | {'int': 5652} |
| `webBotAuthPssKb` | {'int': 5652} |
| `windowRouterPssKb` | {'int': 5652} |
| `xfcePanelPssKb` | {'int': 5652} |
| `xvfbPssKb` | {'int': 5652} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1254} |
| `kind` | {'str': 1254} |
| `source` | {'str': 1254} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5652 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
