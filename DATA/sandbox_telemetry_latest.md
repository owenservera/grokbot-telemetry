# sandbox_telemetry_parse — 2026-12-19 06:17:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6543006 lines=14197
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6383 |
| `process_role_sample` | 6383 |
| `store_fuse_start` | 1421 |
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
| `chromeBrowserPssKb` | {'int': 6383} |
| `chromeGpuPssKb` | {'int': 6383} |
| `chromeOtherPssKb` | {'int': 6383} |
| `chromeProcesses` | {'int': 6383} |
| `chromeProfiles` | {'int': 6383} |
| `chromeRendererMaxPssKb` | {'int': 6383} |
| `chromeRendererPssKb` | {'int': 6383} |
| `chromeRenderers` | {'int': 6383} |
| `chromeTabs` | {'int': 6383} |
| `chromeTabsProbedProfiles` | {'int': 6383} |
| `chromeUtilityPssKb` | {'int': 6383} |
| `desktopPssKb` | {'int': 6383} |
| `hostPssKb` | {'int': 6383} |
| `kind` | {'str': 6383} |
| `memAvailableKb` | {'int': 6383} |
| `memTotalKb` | {'int': 6383} |
| `otherPssKb` | {'int': 6383} |
| `processes` | {'int': 6383} |
| `pssFallbackProcesses` | {'int': 6383} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6383} |
| `boundedLogPssKb` | {'int': 6383} |
| `boxNodeOtherPssKb` | {'int': 6383} |
| `cookiePersistPssKb` | {'int': 6383} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6383} |
| `execDaemonWindowProcesses` | {'int': 6383} |
| `execDaemonWindowPssKb` | {'int': 6383} |
| `kind` | {'str': 6383} |
| `playwrightServerPssKb` | {'int': 6383} |
| `playwrightWorkerPssKb` | {'int': 6383} |
| `sandHostPssKb` | {'int': 6383} |
| `sessionSyncPssKb` | {'int': 6383} |
| `supervisorPssKb` | {'int': 6383} |
| `uaGovernorPssKb` | {'int': 6383} |
| `unrecognizedNodeProcesses` | {'int': 6383} |
| `unrecognizedNodePssKb` | {'int': 6383} |
| `webBotAuthPssKb` | {'int': 6383} |
| `windowRouterPssKb` | {'int': 6383} |
| `xfcePanelPssKb` | {'int': 6383} |
| `xvfbPssKb` | {'int': 6383} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1421} |
| `kind` | {'str': 1421} |
| `source` | {'str': 1421} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6383 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
