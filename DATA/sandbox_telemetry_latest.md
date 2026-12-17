# sandbox_telemetry_parse — 2026-12-17 07:39:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4510954 lines=9809
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4398 |
| `process_role_sample` | 4398 |
| `store_fuse_start` | 1003 |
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
| `chromeBrowserPssKb` | {'int': 4398} |
| `chromeGpuPssKb` | {'int': 4398} |
| `chromeOtherPssKb` | {'int': 4398} |
| `chromeProcesses` | {'int': 4398} |
| `chromeProfiles` | {'int': 4398} |
| `chromeRendererMaxPssKb` | {'int': 4398} |
| `chromeRendererPssKb` | {'int': 4398} |
| `chromeRenderers` | {'int': 4398} |
| `chromeTabs` | {'int': 4398} |
| `chromeTabsProbedProfiles` | {'int': 4398} |
| `chromeUtilityPssKb` | {'int': 4398} |
| `desktopPssKb` | {'int': 4398} |
| `hostPssKb` | {'int': 4398} |
| `kind` | {'str': 4398} |
| `memAvailableKb` | {'int': 4398} |
| `memTotalKb` | {'int': 4398} |
| `otherPssKb` | {'int': 4398} |
| `processes` | {'int': 4398} |
| `pssFallbackProcesses` | {'int': 4398} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4398} |
| `boundedLogPssKb` | {'int': 4398} |
| `boxNodeOtherPssKb` | {'int': 4398} |
| `cookiePersistPssKb` | {'int': 4398} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4398} |
| `execDaemonWindowProcesses` | {'int': 4398} |
| `execDaemonWindowPssKb` | {'int': 4398} |
| `kind` | {'str': 4398} |
| `playwrightServerPssKb` | {'int': 4398} |
| `playwrightWorkerPssKb` | {'int': 4398} |
| `sandHostPssKb` | {'int': 4398} |
| `sessionSyncPssKb` | {'int': 4398} |
| `supervisorPssKb` | {'int': 4398} |
| `uaGovernorPssKb` | {'int': 4398} |
| `unrecognizedNodeProcesses` | {'int': 4398} |
| `unrecognizedNodePssKb` | {'int': 4398} |
| `webBotAuthPssKb` | {'int': 4398} |
| `windowRouterPssKb` | {'int': 4398} |
| `xfcePanelPssKb` | {'int': 4398} |
| `xvfbPssKb` | {'int': 4398} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1003} |
| `kind` | {'str': 1003} |
| `source` | {'str': 1003} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4398 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
