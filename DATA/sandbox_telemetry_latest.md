# sandbox_telemetry_parse — 2026-12-19 00:37:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6293007 lines=13659
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6138 |
| `process_role_sample` | 6138 |
| `store_fuse_start` | 1373 |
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
| `chromeBrowserPssKb` | {'int': 6138} |
| `chromeGpuPssKb` | {'int': 6138} |
| `chromeOtherPssKb` | {'int': 6138} |
| `chromeProcesses` | {'int': 6138} |
| `chromeProfiles` | {'int': 6138} |
| `chromeRendererMaxPssKb` | {'int': 6138} |
| `chromeRendererPssKb` | {'int': 6138} |
| `chromeRenderers` | {'int': 6138} |
| `chromeTabs` | {'int': 6138} |
| `chromeTabsProbedProfiles` | {'int': 6138} |
| `chromeUtilityPssKb` | {'int': 6138} |
| `desktopPssKb` | {'int': 6138} |
| `hostPssKb` | {'int': 6138} |
| `kind` | {'str': 6138} |
| `memAvailableKb` | {'int': 6138} |
| `memTotalKb` | {'int': 6138} |
| `otherPssKb` | {'int': 6138} |
| `processes` | {'int': 6138} |
| `pssFallbackProcesses` | {'int': 6138} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6138} |
| `boundedLogPssKb` | {'int': 6138} |
| `boxNodeOtherPssKb` | {'int': 6138} |
| `cookiePersistPssKb` | {'int': 6138} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6138} |
| `execDaemonWindowProcesses` | {'int': 6138} |
| `execDaemonWindowPssKb` | {'int': 6138} |
| `kind` | {'str': 6138} |
| `playwrightServerPssKb` | {'int': 6138} |
| `playwrightWorkerPssKb` | {'int': 6138} |
| `sandHostPssKb` | {'int': 6138} |
| `sessionSyncPssKb` | {'int': 6138} |
| `supervisorPssKb` | {'int': 6138} |
| `uaGovernorPssKb` | {'int': 6138} |
| `unrecognizedNodeProcesses` | {'int': 6138} |
| `unrecognizedNodePssKb` | {'int': 6138} |
| `webBotAuthPssKb` | {'int': 6138} |
| `windowRouterPssKb` | {'int': 6138} |
| `xfcePanelPssKb` | {'int': 6138} |
| `xvfbPssKb` | {'int': 6138} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1373} |
| `kind` | {'str': 1373} |
| `source` | {'str': 1373} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6138 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
