# sandbox_telemetry_parse — 2026-12-19 06:04:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6531793 lines=14173
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6372 |
| `process_role_sample` | 6372 |
| `store_fuse_start` | 1419 |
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
| `chromeBrowserPssKb` | {'int': 6372} |
| `chromeGpuPssKb` | {'int': 6372} |
| `chromeOtherPssKb` | {'int': 6372} |
| `chromeProcesses` | {'int': 6372} |
| `chromeProfiles` | {'int': 6372} |
| `chromeRendererMaxPssKb` | {'int': 6372} |
| `chromeRendererPssKb` | {'int': 6372} |
| `chromeRenderers` | {'int': 6372} |
| `chromeTabs` | {'int': 6372} |
| `chromeTabsProbedProfiles` | {'int': 6372} |
| `chromeUtilityPssKb` | {'int': 6372} |
| `desktopPssKb` | {'int': 6372} |
| `hostPssKb` | {'int': 6372} |
| `kind` | {'str': 6372} |
| `memAvailableKb` | {'int': 6372} |
| `memTotalKb` | {'int': 6372} |
| `otherPssKb` | {'int': 6372} |
| `processes` | {'int': 6372} |
| `pssFallbackProcesses` | {'int': 6372} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6372} |
| `boundedLogPssKb` | {'int': 6372} |
| `boxNodeOtherPssKb` | {'int': 6372} |
| `cookiePersistPssKb` | {'int': 6372} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6372} |
| `execDaemonWindowProcesses` | {'int': 6372} |
| `execDaemonWindowPssKb` | {'int': 6372} |
| `kind` | {'str': 6372} |
| `playwrightServerPssKb` | {'int': 6372} |
| `playwrightWorkerPssKb` | {'int': 6372} |
| `sandHostPssKb` | {'int': 6372} |
| `sessionSyncPssKb` | {'int': 6372} |
| `supervisorPssKb` | {'int': 6372} |
| `uaGovernorPssKb` | {'int': 6372} |
| `unrecognizedNodeProcesses` | {'int': 6372} |
| `unrecognizedNodePssKb` | {'int': 6372} |
| `webBotAuthPssKb` | {'int': 6372} |
| `windowRouterPssKb` | {'int': 6372} |
| `xfcePanelPssKb` | {'int': 6372} |
| `xvfbPssKb` | {'int': 6372} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1419} |
| `kind` | {'str': 1419} |
| `source` | {'str': 1419} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6372 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
