# sandbox_telemetry_parse — 2026-12-23 06:08:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8283349 lines=17964
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8080 |
| `process_role_sample` | 8080 |
| `store_fuse_start` | 1792 |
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
| `chromeBrowserPssKb` | {'int': 8080} |
| `chromeGpuPssKb` | {'int': 8080} |
| `chromeOtherPssKb` | {'int': 8080} |
| `chromeProcesses` | {'int': 8080} |
| `chromeProfiles` | {'int': 8080} |
| `chromeRendererMaxPssKb` | {'int': 8080} |
| `chromeRendererPssKb` | {'int': 8080} |
| `chromeRenderers` | {'int': 8080} |
| `chromeTabs` | {'int': 8080} |
| `chromeTabsProbedProfiles` | {'int': 8080} |
| `chromeUtilityPssKb` | {'int': 8080} |
| `desktopPssKb` | {'int': 8080} |
| `hostPssKb` | {'int': 8080} |
| `kind` | {'str': 8080} |
| `memAvailableKb` | {'int': 8080} |
| `memTotalKb` | {'int': 8080} |
| `otherPssKb` | {'int': 8080} |
| `processes` | {'int': 8080} |
| `pssFallbackProcesses` | {'int': 8080} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8080} |
| `boundedLogPssKb` | {'int': 8080} |
| `boxNodeOtherPssKb` | {'int': 8080} |
| `cookiePersistPssKb` | {'int': 8080} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8080} |
| `execDaemonWindowProcesses` | {'int': 8080} |
| `execDaemonWindowPssKb` | {'int': 8080} |
| `kind` | {'str': 8080} |
| `playwrightServerPssKb` | {'int': 8080} |
| `playwrightWorkerPssKb` | {'int': 8080} |
| `sandHostPssKb` | {'int': 8080} |
| `sessionSyncPssKb` | {'int': 8080} |
| `supervisorPssKb` | {'int': 8080} |
| `uaGovernorPssKb` | {'int': 8080} |
| `unrecognizedNodeProcesses` | {'int': 8080} |
| `unrecognizedNodePssKb` | {'int': 8080} |
| `webBotAuthPssKb` | {'int': 8080} |
| `windowRouterPssKb` | {'int': 8080} |
| `xfcePanelPssKb` | {'int': 8080} |
| `xvfbPssKb` | {'int': 8080} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1792} |
| `kind` | {'str': 1792} |
| `source` | {'str': 1792} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8080 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
