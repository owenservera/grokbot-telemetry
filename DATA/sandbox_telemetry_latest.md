# sandbox_telemetry_parse — 2026-12-16 14:48:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3730683 lines=8144
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3637 |
| `process_role_sample` | 3637 |
| `store_fuse_start` | 860 |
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
| `chromeBrowserPssKb` | {'int': 3637} |
| `chromeGpuPssKb` | {'int': 3637} |
| `chromeOtherPssKb` | {'int': 3637} |
| `chromeProcesses` | {'int': 3637} |
| `chromeProfiles` | {'int': 3637} |
| `chromeRendererMaxPssKb` | {'int': 3637} |
| `chromeRendererPssKb` | {'int': 3637} |
| `chromeRenderers` | {'int': 3637} |
| `chromeTabs` | {'int': 3637} |
| `chromeTabsProbedProfiles` | {'int': 3637} |
| `chromeUtilityPssKb` | {'int': 3637} |
| `desktopPssKb` | {'int': 3637} |
| `hostPssKb` | {'int': 3637} |
| `kind` | {'str': 3637} |
| `memAvailableKb` | {'int': 3637} |
| `memTotalKb` | {'int': 3637} |
| `otherPssKb` | {'int': 3637} |
| `processes` | {'int': 3637} |
| `pssFallbackProcesses` | {'int': 3637} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3637} |
| `boundedLogPssKb` | {'int': 3637} |
| `boxNodeOtherPssKb` | {'int': 3637} |
| `cookiePersistPssKb` | {'int': 3637} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3637} |
| `execDaemonWindowProcesses` | {'int': 3637} |
| `execDaemonWindowPssKb` | {'int': 3637} |
| `kind` | {'str': 3637} |
| `playwrightServerPssKb` | {'int': 3637} |
| `playwrightWorkerPssKb` | {'int': 3637} |
| `sandHostPssKb` | {'int': 3637} |
| `sessionSyncPssKb` | {'int': 3637} |
| `supervisorPssKb` | {'int': 3637} |
| `uaGovernorPssKb` | {'int': 3637} |
| `unrecognizedNodeProcesses` | {'int': 3637} |
| `unrecognizedNodePssKb` | {'int': 3637} |
| `webBotAuthPssKb` | {'int': 3637} |
| `windowRouterPssKb` | {'int': 3637} |
| `xfcePanelPssKb` | {'int': 3637} |
| `xvfbPssKb` | {'int': 3637} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 860} |
| `kind` | {'str': 860} |
| `source` | {'str': 860} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3637 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
