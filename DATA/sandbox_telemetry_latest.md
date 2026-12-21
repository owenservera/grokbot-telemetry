# sandbox_telemetry_parse — 2026-12-21 04:06:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6611601 lines=14344
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6450 |
| `process_role_sample` | 6450 |
| `store_fuse_start` | 1432 |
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
| `chromeBrowserPssKb` | {'int': 6450} |
| `chromeGpuPssKb` | {'int': 6450} |
| `chromeOtherPssKb` | {'int': 6450} |
| `chromeProcesses` | {'int': 6450} |
| `chromeProfiles` | {'int': 6450} |
| `chromeRendererMaxPssKb` | {'int': 6450} |
| `chromeRendererPssKb` | {'int': 6450} |
| `chromeRenderers` | {'int': 6450} |
| `chromeTabs` | {'int': 6450} |
| `chromeTabsProbedProfiles` | {'int': 6450} |
| `chromeUtilityPssKb` | {'int': 6450} |
| `desktopPssKb` | {'int': 6450} |
| `hostPssKb` | {'int': 6450} |
| `kind` | {'str': 6450} |
| `memAvailableKb` | {'int': 6450} |
| `memTotalKb` | {'int': 6450} |
| `otherPssKb` | {'int': 6450} |
| `processes` | {'int': 6450} |
| `pssFallbackProcesses` | {'int': 6450} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6450} |
| `boundedLogPssKb` | {'int': 6450} |
| `boxNodeOtherPssKb` | {'int': 6450} |
| `cookiePersistPssKb` | {'int': 6450} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6450} |
| `execDaemonWindowProcesses` | {'int': 6450} |
| `execDaemonWindowPssKb` | {'int': 6450} |
| `kind` | {'str': 6450} |
| `playwrightServerPssKb` | {'int': 6450} |
| `playwrightWorkerPssKb` | {'int': 6450} |
| `sandHostPssKb` | {'int': 6450} |
| `sessionSyncPssKb` | {'int': 6450} |
| `supervisorPssKb` | {'int': 6450} |
| `uaGovernorPssKb` | {'int': 6450} |
| `unrecognizedNodeProcesses` | {'int': 6450} |
| `unrecognizedNodePssKb` | {'int': 6450} |
| `webBotAuthPssKb` | {'int': 6450} |
| `windowRouterPssKb` | {'int': 6450} |
| `xfcePanelPssKb` | {'int': 6450} |
| `xvfbPssKb` | {'int': 6450} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1432} |
| `kind` | {'str': 1432} |
| `source` | {'str': 1432} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6450 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
