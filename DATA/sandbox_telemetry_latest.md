# sandbox_telemetry_parse — 2026-12-22 07:08:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7344300 lines=15927
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7167 |
| `process_role_sample` | 7167 |
| `store_fuse_start` | 1581 |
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
| `chromeBrowserPssKb` | {'int': 7167} |
| `chromeGpuPssKb` | {'int': 7167} |
| `chromeOtherPssKb` | {'int': 7167} |
| `chromeProcesses` | {'int': 7167} |
| `chromeProfiles` | {'int': 7167} |
| `chromeRendererMaxPssKb` | {'int': 7167} |
| `chromeRendererPssKb` | {'int': 7167} |
| `chromeRenderers` | {'int': 7167} |
| `chromeTabs` | {'int': 7167} |
| `chromeTabsProbedProfiles` | {'int': 7167} |
| `chromeUtilityPssKb` | {'int': 7167} |
| `desktopPssKb` | {'int': 7167} |
| `hostPssKb` | {'int': 7167} |
| `kind` | {'str': 7167} |
| `memAvailableKb` | {'int': 7167} |
| `memTotalKb` | {'int': 7167} |
| `otherPssKb` | {'int': 7167} |
| `processes` | {'int': 7167} |
| `pssFallbackProcesses` | {'int': 7167} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7167} |
| `boundedLogPssKb` | {'int': 7167} |
| `boxNodeOtherPssKb` | {'int': 7167} |
| `cookiePersistPssKb` | {'int': 7167} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7167} |
| `execDaemonWindowProcesses` | {'int': 7167} |
| `execDaemonWindowPssKb` | {'int': 7167} |
| `kind` | {'str': 7167} |
| `playwrightServerPssKb` | {'int': 7167} |
| `playwrightWorkerPssKb` | {'int': 7167} |
| `sandHostPssKb` | {'int': 7167} |
| `sessionSyncPssKb` | {'int': 7167} |
| `supervisorPssKb` | {'int': 7167} |
| `uaGovernorPssKb` | {'int': 7167} |
| `unrecognizedNodeProcesses` | {'int': 7167} |
| `unrecognizedNodePssKb` | {'int': 7167} |
| `webBotAuthPssKb` | {'int': 7167} |
| `windowRouterPssKb` | {'int': 7167} |
| `xfcePanelPssKb` | {'int': 7167} |
| `xvfbPssKb` | {'int': 7167} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1581} |
| `kind` | {'str': 1581} |
| `source` | {'str': 1581} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7167 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
