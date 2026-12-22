# sandbox_telemetry_parse — 2026-12-22 02:53:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7164226 lines=15535
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6991 |
| `process_role_sample` | 6991 |
| `store_fuse_start` | 1541 |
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
| `chromeBrowserPssKb` | {'int': 6991} |
| `chromeGpuPssKb` | {'int': 6991} |
| `chromeOtherPssKb` | {'int': 6991} |
| `chromeProcesses` | {'int': 6991} |
| `chromeProfiles` | {'int': 6991} |
| `chromeRendererMaxPssKb` | {'int': 6991} |
| `chromeRendererPssKb` | {'int': 6991} |
| `chromeRenderers` | {'int': 6991} |
| `chromeTabs` | {'int': 6991} |
| `chromeTabsProbedProfiles` | {'int': 6991} |
| `chromeUtilityPssKb` | {'int': 6991} |
| `desktopPssKb` | {'int': 6991} |
| `hostPssKb` | {'int': 6991} |
| `kind` | {'str': 6991} |
| `memAvailableKb` | {'int': 6991} |
| `memTotalKb` | {'int': 6991} |
| `otherPssKb` | {'int': 6991} |
| `processes` | {'int': 6991} |
| `pssFallbackProcesses` | {'int': 6991} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6991} |
| `boundedLogPssKb` | {'int': 6991} |
| `boxNodeOtherPssKb` | {'int': 6991} |
| `cookiePersistPssKb` | {'int': 6991} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6991} |
| `execDaemonWindowProcesses` | {'int': 6991} |
| `execDaemonWindowPssKb` | {'int': 6991} |
| `kind` | {'str': 6991} |
| `playwrightServerPssKb` | {'int': 6991} |
| `playwrightWorkerPssKb` | {'int': 6991} |
| `sandHostPssKb` | {'int': 6991} |
| `sessionSyncPssKb` | {'int': 6991} |
| `supervisorPssKb` | {'int': 6991} |
| `uaGovernorPssKb` | {'int': 6991} |
| `unrecognizedNodeProcesses` | {'int': 6991} |
| `unrecognizedNodePssKb` | {'int': 6991} |
| `webBotAuthPssKb` | {'int': 6991} |
| `windowRouterPssKb` | {'int': 6991} |
| `xfcePanelPssKb` | {'int': 6991} |
| `xvfbPssKb` | {'int': 6991} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1541} |
| `kind` | {'str': 1541} |
| `source` | {'str': 1541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6991 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
