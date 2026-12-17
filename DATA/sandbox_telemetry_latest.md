# sandbox_telemetry_parse — 2026-12-17 03:00:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4294379 lines=9344
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4187 |
| `process_role_sample` | 4187 |
| `store_fuse_start` | 960 |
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
| `chromeBrowserPssKb` | {'int': 4187} |
| `chromeGpuPssKb` | {'int': 4187} |
| `chromeOtherPssKb` | {'int': 4187} |
| `chromeProcesses` | {'int': 4187} |
| `chromeProfiles` | {'int': 4187} |
| `chromeRendererMaxPssKb` | {'int': 4187} |
| `chromeRendererPssKb` | {'int': 4187} |
| `chromeRenderers` | {'int': 4187} |
| `chromeTabs` | {'int': 4187} |
| `chromeTabsProbedProfiles` | {'int': 4187} |
| `chromeUtilityPssKb` | {'int': 4187} |
| `desktopPssKb` | {'int': 4187} |
| `hostPssKb` | {'int': 4187} |
| `kind` | {'str': 4187} |
| `memAvailableKb` | {'int': 4187} |
| `memTotalKb` | {'int': 4187} |
| `otherPssKb` | {'int': 4187} |
| `processes` | {'int': 4187} |
| `pssFallbackProcesses` | {'int': 4187} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4187} |
| `boundedLogPssKb` | {'int': 4187} |
| `boxNodeOtherPssKb` | {'int': 4187} |
| `cookiePersistPssKb` | {'int': 4187} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4187} |
| `execDaemonWindowProcesses` | {'int': 4187} |
| `execDaemonWindowPssKb` | {'int': 4187} |
| `kind` | {'str': 4187} |
| `playwrightServerPssKb` | {'int': 4187} |
| `playwrightWorkerPssKb` | {'int': 4187} |
| `sandHostPssKb` | {'int': 4187} |
| `sessionSyncPssKb` | {'int': 4187} |
| `supervisorPssKb` | {'int': 4187} |
| `uaGovernorPssKb` | {'int': 4187} |
| `unrecognizedNodeProcesses` | {'int': 4187} |
| `unrecognizedNodePssKb` | {'int': 4187} |
| `webBotAuthPssKb` | {'int': 4187} |
| `windowRouterPssKb` | {'int': 4187} |
| `xfcePanelPssKb` | {'int': 4187} |
| `xvfbPssKb` | {'int': 4187} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 960} |
| `kind` | {'str': 960} |
| `source` | {'str': 960} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4187 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
