# sandbox_telemetry_parse — 2026-12-19 03:06:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6411028 lines=13909
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6254 |
| `process_role_sample` | 6254 |
| `store_fuse_start` | 1391 |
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
| `chromeBrowserPssKb` | {'int': 6254} |
| `chromeGpuPssKb` | {'int': 6254} |
| `chromeOtherPssKb` | {'int': 6254} |
| `chromeProcesses` | {'int': 6254} |
| `chromeProfiles` | {'int': 6254} |
| `chromeRendererMaxPssKb` | {'int': 6254} |
| `chromeRendererPssKb` | {'int': 6254} |
| `chromeRenderers` | {'int': 6254} |
| `chromeTabs` | {'int': 6254} |
| `chromeTabsProbedProfiles` | {'int': 6254} |
| `chromeUtilityPssKb` | {'int': 6254} |
| `desktopPssKb` | {'int': 6254} |
| `hostPssKb` | {'int': 6254} |
| `kind` | {'str': 6254} |
| `memAvailableKb` | {'int': 6254} |
| `memTotalKb` | {'int': 6254} |
| `otherPssKb` | {'int': 6254} |
| `processes` | {'int': 6254} |
| `pssFallbackProcesses` | {'int': 6254} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6254} |
| `boundedLogPssKb` | {'int': 6254} |
| `boxNodeOtherPssKb` | {'int': 6254} |
| `cookiePersistPssKb` | {'int': 6254} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6254} |
| `execDaemonWindowProcesses` | {'int': 6254} |
| `execDaemonWindowPssKb` | {'int': 6254} |
| `kind` | {'str': 6254} |
| `playwrightServerPssKb` | {'int': 6254} |
| `playwrightWorkerPssKb` | {'int': 6254} |
| `sandHostPssKb` | {'int': 6254} |
| `sessionSyncPssKb` | {'int': 6254} |
| `supervisorPssKb` | {'int': 6254} |
| `uaGovernorPssKb` | {'int': 6254} |
| `unrecognizedNodeProcesses` | {'int': 6254} |
| `unrecognizedNodePssKb` | {'int': 6254} |
| `webBotAuthPssKb` | {'int': 6254} |
| `windowRouterPssKb` | {'int': 6254} |
| `xfcePanelPssKb` | {'int': 6254} |
| `xvfbPssKb` | {'int': 6254} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1391} |
| `kind` | {'str': 1391} |
| `source` | {'str': 1391} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6254 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
