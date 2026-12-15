# sandbox_telemetry_parse — 2026-12-15 09:10:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2441323 lines=5361
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2382 |
| `process_role_sample` | 2382 |
| `store_fuse_start` | 589 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2382} |
| `chromeGpuPssKb` | {'int': 2382} |
| `chromeOtherPssKb` | {'int': 2382} |
| `chromeProcesses` | {'int': 2382} |
| `chromeProfiles` | {'int': 2382} |
| `chromeRendererMaxPssKb` | {'int': 2382} |
| `chromeRendererPssKb` | {'int': 2382} |
| `chromeRenderers` | {'int': 2382} |
| `chromeTabs` | {'int': 2382} |
| `chromeTabsProbedProfiles` | {'int': 2382} |
| `chromeUtilityPssKb` | {'int': 2382} |
| `desktopPssKb` | {'int': 2382} |
| `hostPssKb` | {'int': 2382} |
| `kind` | {'str': 2382} |
| `memAvailableKb` | {'int': 2382} |
| `memTotalKb` | {'int': 2382} |
| `otherPssKb` | {'int': 2382} |
| `processes` | {'int': 2382} |
| `pssFallbackProcesses` | {'int': 2382} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2382} |
| `boundedLogPssKb` | {'int': 2382} |
| `boxNodeOtherPssKb` | {'int': 2382} |
| `cookiePersistPssKb` | {'int': 2382} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2382} |
| `execDaemonWindowProcesses` | {'int': 2382} |
| `execDaemonWindowPssKb` | {'int': 2382} |
| `kind` | {'str': 2382} |
| `playwrightServerPssKb` | {'int': 2382} |
| `playwrightWorkerPssKb` | {'int': 2382} |
| `sandHostPssKb` | {'int': 2382} |
| `sessionSyncPssKb` | {'int': 2382} |
| `supervisorPssKb` | {'int': 2382} |
| `uaGovernorPssKb` | {'int': 2382} |
| `unrecognizedNodeProcesses` | {'int': 2382} |
| `unrecognizedNodePssKb` | {'int': 2382} |
| `webBotAuthPssKb` | {'int': 2382} |
| `windowRouterPssKb` | {'int': 2382} |
| `xfcePanelPssKb` | {'int': 2382} |
| `xvfbPssKb` | {'int': 2382} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 589} |
| `kind` | {'str': 589} |
| `source` | {'str': 589} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2382 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
