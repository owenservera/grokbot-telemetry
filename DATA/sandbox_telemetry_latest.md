# sandbox_telemetry_parse — 2026-12-16 12:24:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3618010 lines=7905
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3527 |
| `process_role_sample` | 3527 |
| `store_fuse_start` | 841 |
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
| `chromeBrowserPssKb` | {'int': 3527} |
| `chromeGpuPssKb` | {'int': 3527} |
| `chromeOtherPssKb` | {'int': 3527} |
| `chromeProcesses` | {'int': 3527} |
| `chromeProfiles` | {'int': 3527} |
| `chromeRendererMaxPssKb` | {'int': 3527} |
| `chromeRendererPssKb` | {'int': 3527} |
| `chromeRenderers` | {'int': 3527} |
| `chromeTabs` | {'int': 3527} |
| `chromeTabsProbedProfiles` | {'int': 3527} |
| `chromeUtilityPssKb` | {'int': 3527} |
| `desktopPssKb` | {'int': 3527} |
| `hostPssKb` | {'int': 3527} |
| `kind` | {'str': 3527} |
| `memAvailableKb` | {'int': 3527} |
| `memTotalKb` | {'int': 3527} |
| `otherPssKb` | {'int': 3527} |
| `processes` | {'int': 3527} |
| `pssFallbackProcesses` | {'int': 3527} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3527} |
| `boundedLogPssKb` | {'int': 3527} |
| `boxNodeOtherPssKb` | {'int': 3527} |
| `cookiePersistPssKb` | {'int': 3527} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3527} |
| `execDaemonWindowProcesses` | {'int': 3527} |
| `execDaemonWindowPssKb` | {'int': 3527} |
| `kind` | {'str': 3527} |
| `playwrightServerPssKb` | {'int': 3527} |
| `playwrightWorkerPssKb` | {'int': 3527} |
| `sandHostPssKb` | {'int': 3527} |
| `sessionSyncPssKb` | {'int': 3527} |
| `supervisorPssKb` | {'int': 3527} |
| `uaGovernorPssKb` | {'int': 3527} |
| `unrecognizedNodeProcesses` | {'int': 3527} |
| `unrecognizedNodePssKb` | {'int': 3527} |
| `webBotAuthPssKb` | {'int': 3527} |
| `windowRouterPssKb` | {'int': 3527} |
| `xfcePanelPssKb` | {'int': 3527} |
| `xvfbPssKb` | {'int': 3527} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 841} |
| `kind` | {'str': 841} |
| `source` | {'str': 841} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3527 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
