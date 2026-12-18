# sandbox_telemetry_parse — 2026-12-18 07:37:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5585898 lines=12118
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5447 |
| `process_role_sample` | 5447 |
| `store_fuse_start` | 1214 |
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
| `chromeBrowserPssKb` | {'int': 5447} |
| `chromeGpuPssKb` | {'int': 5447} |
| `chromeOtherPssKb` | {'int': 5447} |
| `chromeProcesses` | {'int': 5447} |
| `chromeProfiles` | {'int': 5447} |
| `chromeRendererMaxPssKb` | {'int': 5447} |
| `chromeRendererPssKb` | {'int': 5447} |
| `chromeRenderers` | {'int': 5447} |
| `chromeTabs` | {'int': 5447} |
| `chromeTabsProbedProfiles` | {'int': 5447} |
| `chromeUtilityPssKb` | {'int': 5447} |
| `desktopPssKb` | {'int': 5447} |
| `hostPssKb` | {'int': 5447} |
| `kind` | {'str': 5447} |
| `memAvailableKb` | {'int': 5447} |
| `memTotalKb` | {'int': 5447} |
| `otherPssKb` | {'int': 5447} |
| `processes` | {'int': 5447} |
| `pssFallbackProcesses` | {'int': 5447} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5447} |
| `boundedLogPssKb` | {'int': 5447} |
| `boxNodeOtherPssKb` | {'int': 5447} |
| `cookiePersistPssKb` | {'int': 5447} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5447} |
| `execDaemonWindowProcesses` | {'int': 5447} |
| `execDaemonWindowPssKb` | {'int': 5447} |
| `kind` | {'str': 5447} |
| `playwrightServerPssKb` | {'int': 5447} |
| `playwrightWorkerPssKb` | {'int': 5447} |
| `sandHostPssKb` | {'int': 5447} |
| `sessionSyncPssKb` | {'int': 5447} |
| `supervisorPssKb` | {'int': 5447} |
| `uaGovernorPssKb` | {'int': 5447} |
| `unrecognizedNodeProcesses` | {'int': 5447} |
| `unrecognizedNodePssKb` | {'int': 5447} |
| `webBotAuthPssKb` | {'int': 5447} |
| `windowRouterPssKb` | {'int': 5447} |
| `xfcePanelPssKb` | {'int': 5447} |
| `xvfbPssKb` | {'int': 5447} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1214} |
| `kind` | {'str': 1214} |
| `source` | {'str': 1214} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5447 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
