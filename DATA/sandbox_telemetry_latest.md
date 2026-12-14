# sandbox_telemetry_parse — 2026-12-14 14:16:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1634021 lines=3614
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1596 |
| `process_role_sample` | 1596 |
| `store_fuse_start` | 414 |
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
| `chromeBrowserPssKb` | {'int': 1596} |
| `chromeGpuPssKb` | {'int': 1596} |
| `chromeOtherPssKb` | {'int': 1596} |
| `chromeProcesses` | {'int': 1596} |
| `chromeProfiles` | {'int': 1596} |
| `chromeRendererMaxPssKb` | {'int': 1596} |
| `chromeRendererPssKb` | {'int': 1596} |
| `chromeRenderers` | {'int': 1596} |
| `chromeTabs` | {'int': 1596} |
| `chromeTabsProbedProfiles` | {'int': 1596} |
| `chromeUtilityPssKb` | {'int': 1596} |
| `desktopPssKb` | {'int': 1596} |
| `hostPssKb` | {'int': 1596} |
| `kind` | {'str': 1596} |
| `memAvailableKb` | {'int': 1596} |
| `memTotalKb` | {'int': 1596} |
| `otherPssKb` | {'int': 1596} |
| `processes` | {'int': 1596} |
| `pssFallbackProcesses` | {'int': 1596} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1596} |
| `boundedLogPssKb` | {'int': 1596} |
| `boxNodeOtherPssKb` | {'int': 1596} |
| `cookiePersistPssKb` | {'int': 1596} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1596} |
| `execDaemonWindowProcesses` | {'int': 1596} |
| `execDaemonWindowPssKb` | {'int': 1596} |
| `kind` | {'str': 1596} |
| `playwrightServerPssKb` | {'int': 1596} |
| `playwrightWorkerPssKb` | {'int': 1596} |
| `sandHostPssKb` | {'int': 1596} |
| `sessionSyncPssKb` | {'int': 1596} |
| `supervisorPssKb` | {'int': 1596} |
| `uaGovernorPssKb` | {'int': 1596} |
| `unrecognizedNodeProcesses` | {'int': 1596} |
| `unrecognizedNodePssKb` | {'int': 1596} |
| `webBotAuthPssKb` | {'int': 1596} |
| `windowRouterPssKb` | {'int': 1596} |
| `xfcePanelPssKb` | {'int': 1596} |
| `xvfbPssKb` | {'int': 1596} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 414} |
| `kind` | {'str': 414} |
| `source` | {'str': 414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1596 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
