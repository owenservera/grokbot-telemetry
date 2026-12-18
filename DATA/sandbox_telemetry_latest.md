# sandbox_telemetry_parse — 2026-12-18 12:12:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5790016 lines=12556
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5647 |
| `process_role_sample` | 5647 |
| `store_fuse_start` | 1252 |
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
| `chromeBrowserPssKb` | {'int': 5647} |
| `chromeGpuPssKb` | {'int': 5647} |
| `chromeOtherPssKb` | {'int': 5647} |
| `chromeProcesses` | {'int': 5647} |
| `chromeProfiles` | {'int': 5647} |
| `chromeRendererMaxPssKb` | {'int': 5647} |
| `chromeRendererPssKb` | {'int': 5647} |
| `chromeRenderers` | {'int': 5647} |
| `chromeTabs` | {'int': 5647} |
| `chromeTabsProbedProfiles` | {'int': 5647} |
| `chromeUtilityPssKb` | {'int': 5647} |
| `desktopPssKb` | {'int': 5647} |
| `hostPssKb` | {'int': 5647} |
| `kind` | {'str': 5647} |
| `memAvailableKb` | {'int': 5647} |
| `memTotalKb` | {'int': 5647} |
| `otherPssKb` | {'int': 5647} |
| `processes` | {'int': 5647} |
| `pssFallbackProcesses` | {'int': 5647} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5647} |
| `boundedLogPssKb` | {'int': 5647} |
| `boxNodeOtherPssKb` | {'int': 5647} |
| `cookiePersistPssKb` | {'int': 5647} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5647} |
| `execDaemonWindowProcesses` | {'int': 5647} |
| `execDaemonWindowPssKb` | {'int': 5647} |
| `kind` | {'str': 5647} |
| `playwrightServerPssKb` | {'int': 5647} |
| `playwrightWorkerPssKb` | {'int': 5647} |
| `sandHostPssKb` | {'int': 5647} |
| `sessionSyncPssKb` | {'int': 5647} |
| `supervisorPssKb` | {'int': 5647} |
| `uaGovernorPssKb` | {'int': 5647} |
| `unrecognizedNodeProcesses` | {'int': 5647} |
| `unrecognizedNodePssKb` | {'int': 5647} |
| `webBotAuthPssKb` | {'int': 5647} |
| `windowRouterPssKb` | {'int': 5647} |
| `xfcePanelPssKb` | {'int': 5647} |
| `xvfbPssKb` | {'int': 5647} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1252} |
| `kind` | {'str': 1252} |
| `source` | {'str': 1252} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5647 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
