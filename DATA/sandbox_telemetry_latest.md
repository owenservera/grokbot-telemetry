# sandbox_telemetry_parse — 2026-12-15 23:50:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3089627 lines=6763
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3013 |
| `process_role_sample` | 3013 |
| `store_fuse_start` | 727 |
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
| `chromeBrowserPssKb` | {'int': 3013} |
| `chromeGpuPssKb` | {'int': 3013} |
| `chromeOtherPssKb` | {'int': 3013} |
| `chromeProcesses` | {'int': 3013} |
| `chromeProfiles` | {'int': 3013} |
| `chromeRendererMaxPssKb` | {'int': 3013} |
| `chromeRendererPssKb` | {'int': 3013} |
| `chromeRenderers` | {'int': 3013} |
| `chromeTabs` | {'int': 3013} |
| `chromeTabsProbedProfiles` | {'int': 3013} |
| `chromeUtilityPssKb` | {'int': 3013} |
| `desktopPssKb` | {'int': 3013} |
| `hostPssKb` | {'int': 3013} |
| `kind` | {'str': 3013} |
| `memAvailableKb` | {'int': 3013} |
| `memTotalKb` | {'int': 3013} |
| `otherPssKb` | {'int': 3013} |
| `processes` | {'int': 3013} |
| `pssFallbackProcesses` | {'int': 3013} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3013} |
| `boundedLogPssKb` | {'int': 3013} |
| `boxNodeOtherPssKb` | {'int': 3013} |
| `cookiePersistPssKb` | {'int': 3013} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3013} |
| `execDaemonWindowProcesses` | {'int': 3013} |
| `execDaemonWindowPssKb` | {'int': 3013} |
| `kind` | {'str': 3013} |
| `playwrightServerPssKb` | {'int': 3013} |
| `playwrightWorkerPssKb` | {'int': 3013} |
| `sandHostPssKb` | {'int': 3013} |
| `sessionSyncPssKb` | {'int': 3013} |
| `supervisorPssKb` | {'int': 3013} |
| `uaGovernorPssKb` | {'int': 3013} |
| `unrecognizedNodeProcesses` | {'int': 3013} |
| `unrecognizedNodePssKb` | {'int': 3013} |
| `webBotAuthPssKb` | {'int': 3013} |
| `windowRouterPssKb` | {'int': 3013} |
| `xfcePanelPssKb` | {'int': 3013} |
| `xvfbPssKb` | {'int': 3013} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 727} |
| `kind` | {'str': 727} |
| `source` | {'str': 727} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3013 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
