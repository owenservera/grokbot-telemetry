# sandbox_telemetry_parse — 2026-12-18 02:26:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5358169 lines=11626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5224 |
| `process_role_sample` | 5224 |
| `store_fuse_start` | 1168 |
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
| `chromeBrowserPssKb` | {'int': 5224} |
| `chromeGpuPssKb` | {'int': 5224} |
| `chromeOtherPssKb` | {'int': 5224} |
| `chromeProcesses` | {'int': 5224} |
| `chromeProfiles` | {'int': 5224} |
| `chromeRendererMaxPssKb` | {'int': 5224} |
| `chromeRendererPssKb` | {'int': 5224} |
| `chromeRenderers` | {'int': 5224} |
| `chromeTabs` | {'int': 5224} |
| `chromeTabsProbedProfiles` | {'int': 5224} |
| `chromeUtilityPssKb` | {'int': 5224} |
| `desktopPssKb` | {'int': 5224} |
| `hostPssKb` | {'int': 5224} |
| `kind` | {'str': 5224} |
| `memAvailableKb` | {'int': 5224} |
| `memTotalKb` | {'int': 5224} |
| `otherPssKb` | {'int': 5224} |
| `processes` | {'int': 5224} |
| `pssFallbackProcesses` | {'int': 5224} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5224} |
| `boundedLogPssKb` | {'int': 5224} |
| `boxNodeOtherPssKb` | {'int': 5224} |
| `cookiePersistPssKb` | {'int': 5224} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5224} |
| `execDaemonWindowProcesses` | {'int': 5224} |
| `execDaemonWindowPssKb` | {'int': 5224} |
| `kind` | {'str': 5224} |
| `playwrightServerPssKb` | {'int': 5224} |
| `playwrightWorkerPssKb` | {'int': 5224} |
| `sandHostPssKb` | {'int': 5224} |
| `sessionSyncPssKb` | {'int': 5224} |
| `supervisorPssKb` | {'int': 5224} |
| `uaGovernorPssKb` | {'int': 5224} |
| `unrecognizedNodeProcesses` | {'int': 5224} |
| `unrecognizedNodePssKb` | {'int': 5224} |
| `webBotAuthPssKb` | {'int': 5224} |
| `windowRouterPssKb` | {'int': 5224} |
| `xfcePanelPssKb` | {'int': 5224} |
| `xvfbPssKb` | {'int': 5224} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1168} |
| `kind` | {'str': 1168} |
| `source` | {'str': 1168} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5224 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
