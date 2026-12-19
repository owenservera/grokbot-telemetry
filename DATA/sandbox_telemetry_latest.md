# sandbox_telemetry_parse — 2026-12-19 19:53:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6558464 lines=14232
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6398 |
| `process_role_sample` | 6398 |
| `store_fuse_start` | 1426 |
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
| `chromeBrowserPssKb` | {'int': 6398} |
| `chromeGpuPssKb` | {'int': 6398} |
| `chromeOtherPssKb` | {'int': 6398} |
| `chromeProcesses` | {'int': 6398} |
| `chromeProfiles` | {'int': 6398} |
| `chromeRendererMaxPssKb` | {'int': 6398} |
| `chromeRendererPssKb` | {'int': 6398} |
| `chromeRenderers` | {'int': 6398} |
| `chromeTabs` | {'int': 6398} |
| `chromeTabsProbedProfiles` | {'int': 6398} |
| `chromeUtilityPssKb` | {'int': 6398} |
| `desktopPssKb` | {'int': 6398} |
| `hostPssKb` | {'int': 6398} |
| `kind` | {'str': 6398} |
| `memAvailableKb` | {'int': 6398} |
| `memTotalKb` | {'int': 6398} |
| `otherPssKb` | {'int': 6398} |
| `processes` | {'int': 6398} |
| `pssFallbackProcesses` | {'int': 6398} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6398} |
| `boundedLogPssKb` | {'int': 6398} |
| `boxNodeOtherPssKb` | {'int': 6398} |
| `cookiePersistPssKb` | {'int': 6398} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6398} |
| `execDaemonWindowProcesses` | {'int': 6398} |
| `execDaemonWindowPssKb` | {'int': 6398} |
| `kind` | {'str': 6398} |
| `playwrightServerPssKb` | {'int': 6398} |
| `playwrightWorkerPssKb` | {'int': 6398} |
| `sandHostPssKb` | {'int': 6398} |
| `sessionSyncPssKb` | {'int': 6398} |
| `supervisorPssKb` | {'int': 6398} |
| `uaGovernorPssKb` | {'int': 6398} |
| `unrecognizedNodeProcesses` | {'int': 6398} |
| `unrecognizedNodePssKb` | {'int': 6398} |
| `webBotAuthPssKb` | {'int': 6398} |
| `windowRouterPssKb` | {'int': 6398} |
| `xfcePanelPssKb` | {'int': 6398} |
| `xvfbPssKb` | {'int': 6398} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1426} |
| `kind` | {'str': 1426} |
| `source` | {'str': 1426} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6398 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
