# sandbox_telemetry_parse — 2026-12-19 04:29:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6464368 lines=14027
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6306 |
| `process_role_sample` | 6306 |
| `store_fuse_start` | 1405 |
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
| `chromeBrowserPssKb` | {'int': 6306} |
| `chromeGpuPssKb` | {'int': 6306} |
| `chromeOtherPssKb` | {'int': 6306} |
| `chromeProcesses` | {'int': 6306} |
| `chromeProfiles` | {'int': 6306} |
| `chromeRendererMaxPssKb` | {'int': 6306} |
| `chromeRendererPssKb` | {'int': 6306} |
| `chromeRenderers` | {'int': 6306} |
| `chromeTabs` | {'int': 6306} |
| `chromeTabsProbedProfiles` | {'int': 6306} |
| `chromeUtilityPssKb` | {'int': 6306} |
| `desktopPssKb` | {'int': 6306} |
| `hostPssKb` | {'int': 6306} |
| `kind` | {'str': 6306} |
| `memAvailableKb` | {'int': 6306} |
| `memTotalKb` | {'int': 6306} |
| `otherPssKb` | {'int': 6306} |
| `processes` | {'int': 6306} |
| `pssFallbackProcesses` | {'int': 6306} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6306} |
| `boundedLogPssKb` | {'int': 6306} |
| `boxNodeOtherPssKb` | {'int': 6306} |
| `cookiePersistPssKb` | {'int': 6306} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6306} |
| `execDaemonWindowProcesses` | {'int': 6306} |
| `execDaemonWindowPssKb` | {'int': 6306} |
| `kind` | {'str': 6306} |
| `playwrightServerPssKb` | {'int': 6306} |
| `playwrightWorkerPssKb` | {'int': 6306} |
| `sandHostPssKb` | {'int': 6306} |
| `sessionSyncPssKb` | {'int': 6306} |
| `supervisorPssKb` | {'int': 6306} |
| `uaGovernorPssKb` | {'int': 6306} |
| `unrecognizedNodeProcesses` | {'int': 6306} |
| `unrecognizedNodePssKb` | {'int': 6306} |
| `webBotAuthPssKb` | {'int': 6306} |
| `windowRouterPssKb` | {'int': 6306} |
| `xfcePanelPssKb` | {'int': 6306} |
| `xvfbPssKb` | {'int': 6306} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1405} |
| `kind` | {'str': 1405} |
| `source` | {'str': 1405} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6306 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
