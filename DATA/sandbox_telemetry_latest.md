# sandbox_telemetry_parse — 2026-12-21 16:04:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6692612 lines=14520
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6529 |
| `process_role_sample` | 6529 |
| `store_fuse_start` | 1450 |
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
| `chromeBrowserPssKb` | {'int': 6529} |
| `chromeGpuPssKb` | {'int': 6529} |
| `chromeOtherPssKb` | {'int': 6529} |
| `chromeProcesses` | {'int': 6529} |
| `chromeProfiles` | {'int': 6529} |
| `chromeRendererMaxPssKb` | {'int': 6529} |
| `chromeRendererPssKb` | {'int': 6529} |
| `chromeRenderers` | {'int': 6529} |
| `chromeTabs` | {'int': 6529} |
| `chromeTabsProbedProfiles` | {'int': 6529} |
| `chromeUtilityPssKb` | {'int': 6529} |
| `desktopPssKb` | {'int': 6529} |
| `hostPssKb` | {'int': 6529} |
| `kind` | {'str': 6529} |
| `memAvailableKb` | {'int': 6529} |
| `memTotalKb` | {'int': 6529} |
| `otherPssKb` | {'int': 6529} |
| `processes` | {'int': 6529} |
| `pssFallbackProcesses` | {'int': 6529} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6529} |
| `boundedLogPssKb` | {'int': 6529} |
| `boxNodeOtherPssKb` | {'int': 6529} |
| `cookiePersistPssKb` | {'int': 6529} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6529} |
| `execDaemonWindowProcesses` | {'int': 6529} |
| `execDaemonWindowPssKb` | {'int': 6529} |
| `kind` | {'str': 6529} |
| `playwrightServerPssKb` | {'int': 6529} |
| `playwrightWorkerPssKb` | {'int': 6529} |
| `sandHostPssKb` | {'int': 6529} |
| `sessionSyncPssKb` | {'int': 6529} |
| `supervisorPssKb` | {'int': 6529} |
| `uaGovernorPssKb` | {'int': 6529} |
| `unrecognizedNodeProcesses` | {'int': 6529} |
| `unrecognizedNodePssKb` | {'int': 6529} |
| `webBotAuthPssKb` | {'int': 6529} |
| `windowRouterPssKb` | {'int': 6529} |
| `xfcePanelPssKb` | {'int': 6529} |
| `xvfbPssKb` | {'int': 6529} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1450} |
| `kind` | {'str': 1450} |
| `source` | {'str': 1450} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6529 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
