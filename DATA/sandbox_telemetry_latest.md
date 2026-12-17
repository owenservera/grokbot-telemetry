# sandbox_telemetry_parse — 2026-12-17 21:15:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5131777 lines=11142
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5003 |
| `process_role_sample` | 5003 |
| `store_fuse_start` | 1126 |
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
| `chromeBrowserPssKb` | {'int': 5003} |
| `chromeGpuPssKb` | {'int': 5003} |
| `chromeOtherPssKb` | {'int': 5003} |
| `chromeProcesses` | {'int': 5003} |
| `chromeProfiles` | {'int': 5003} |
| `chromeRendererMaxPssKb` | {'int': 5003} |
| `chromeRendererPssKb` | {'int': 5003} |
| `chromeRenderers` | {'int': 5003} |
| `chromeTabs` | {'int': 5003} |
| `chromeTabsProbedProfiles` | {'int': 5003} |
| `chromeUtilityPssKb` | {'int': 5003} |
| `desktopPssKb` | {'int': 5003} |
| `hostPssKb` | {'int': 5003} |
| `kind` | {'str': 5003} |
| `memAvailableKb` | {'int': 5003} |
| `memTotalKb` | {'int': 5003} |
| `otherPssKb` | {'int': 5003} |
| `processes` | {'int': 5003} |
| `pssFallbackProcesses` | {'int': 5003} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5003} |
| `boundedLogPssKb` | {'int': 5003} |
| `boxNodeOtherPssKb` | {'int': 5003} |
| `cookiePersistPssKb` | {'int': 5003} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5003} |
| `execDaemonWindowProcesses` | {'int': 5003} |
| `execDaemonWindowPssKb` | {'int': 5003} |
| `kind` | {'str': 5003} |
| `playwrightServerPssKb` | {'int': 5003} |
| `playwrightWorkerPssKb` | {'int': 5003} |
| `sandHostPssKb` | {'int': 5003} |
| `sessionSyncPssKb` | {'int': 5003} |
| `supervisorPssKb` | {'int': 5003} |
| `uaGovernorPssKb` | {'int': 5003} |
| `unrecognizedNodeProcesses` | {'int': 5003} |
| `unrecognizedNodePssKb` | {'int': 5003} |
| `webBotAuthPssKb` | {'int': 5003} |
| `windowRouterPssKb` | {'int': 5003} |
| `xfcePanelPssKb` | {'int': 5003} |
| `xvfbPssKb` | {'int': 5003} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1126} |
| `kind` | {'str': 1126} |
| `source` | {'str': 1126} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5003 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
