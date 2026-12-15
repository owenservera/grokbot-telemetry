# sandbox_telemetry_parse — 2026-12-15 22:26:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3026749 lines=6625
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2952 |
| `process_role_sample` | 2952 |
| `store_fuse_start` | 711 |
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
| `chromeBrowserPssKb` | {'int': 2952} |
| `chromeGpuPssKb` | {'int': 2952} |
| `chromeOtherPssKb` | {'int': 2952} |
| `chromeProcesses` | {'int': 2952} |
| `chromeProfiles` | {'int': 2952} |
| `chromeRendererMaxPssKb` | {'int': 2952} |
| `chromeRendererPssKb` | {'int': 2952} |
| `chromeRenderers` | {'int': 2952} |
| `chromeTabs` | {'int': 2952} |
| `chromeTabsProbedProfiles` | {'int': 2952} |
| `chromeUtilityPssKb` | {'int': 2952} |
| `desktopPssKb` | {'int': 2952} |
| `hostPssKb` | {'int': 2952} |
| `kind` | {'str': 2952} |
| `memAvailableKb` | {'int': 2952} |
| `memTotalKb` | {'int': 2952} |
| `otherPssKb` | {'int': 2952} |
| `processes` | {'int': 2952} |
| `pssFallbackProcesses` | {'int': 2952} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2952} |
| `boundedLogPssKb` | {'int': 2952} |
| `boxNodeOtherPssKb` | {'int': 2952} |
| `cookiePersistPssKb` | {'int': 2952} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2952} |
| `execDaemonWindowProcesses` | {'int': 2952} |
| `execDaemonWindowPssKb` | {'int': 2952} |
| `kind` | {'str': 2952} |
| `playwrightServerPssKb` | {'int': 2952} |
| `playwrightWorkerPssKb` | {'int': 2952} |
| `sandHostPssKb` | {'int': 2952} |
| `sessionSyncPssKb` | {'int': 2952} |
| `supervisorPssKb` | {'int': 2952} |
| `uaGovernorPssKb` | {'int': 2952} |
| `unrecognizedNodeProcesses` | {'int': 2952} |
| `unrecognizedNodePssKb` | {'int': 2952} |
| `webBotAuthPssKb` | {'int': 2952} |
| `windowRouterPssKb` | {'int': 2952} |
| `xfcePanelPssKb` | {'int': 2952} |
| `xvfbPssKb` | {'int': 2952} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 711} |
| `kind` | {'str': 711} |
| `source` | {'str': 711} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2952 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
