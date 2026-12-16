# sandbox_telemetry_parse — 2026-12-16 14:31:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3715354 lines=8112
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3622 |
| `process_role_sample` | 3622 |
| `store_fuse_start` | 858 |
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
| `chromeBrowserPssKb` | {'int': 3622} |
| `chromeGpuPssKb` | {'int': 3622} |
| `chromeOtherPssKb` | {'int': 3622} |
| `chromeProcesses` | {'int': 3622} |
| `chromeProfiles` | {'int': 3622} |
| `chromeRendererMaxPssKb` | {'int': 3622} |
| `chromeRendererPssKb` | {'int': 3622} |
| `chromeRenderers` | {'int': 3622} |
| `chromeTabs` | {'int': 3622} |
| `chromeTabsProbedProfiles` | {'int': 3622} |
| `chromeUtilityPssKb` | {'int': 3622} |
| `desktopPssKb` | {'int': 3622} |
| `hostPssKb` | {'int': 3622} |
| `kind` | {'str': 3622} |
| `memAvailableKb` | {'int': 3622} |
| `memTotalKb` | {'int': 3622} |
| `otherPssKb` | {'int': 3622} |
| `processes` | {'int': 3622} |
| `pssFallbackProcesses` | {'int': 3622} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3622} |
| `boundedLogPssKb` | {'int': 3622} |
| `boxNodeOtherPssKb` | {'int': 3622} |
| `cookiePersistPssKb` | {'int': 3622} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3622} |
| `execDaemonWindowProcesses` | {'int': 3622} |
| `execDaemonWindowPssKb` | {'int': 3622} |
| `kind` | {'str': 3622} |
| `playwrightServerPssKb` | {'int': 3622} |
| `playwrightWorkerPssKb` | {'int': 3622} |
| `sandHostPssKb` | {'int': 3622} |
| `sessionSyncPssKb` | {'int': 3622} |
| `supervisorPssKb` | {'int': 3622} |
| `uaGovernorPssKb` | {'int': 3622} |
| `unrecognizedNodeProcesses` | {'int': 3622} |
| `unrecognizedNodePssKb` | {'int': 3622} |
| `webBotAuthPssKb` | {'int': 3622} |
| `windowRouterPssKb` | {'int': 3622} |
| `xfcePanelPssKb` | {'int': 3622} |
| `xvfbPssKb` | {'int': 3622} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 858} |
| `kind` | {'str': 858} |
| `source` | {'str': 858} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3622 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
