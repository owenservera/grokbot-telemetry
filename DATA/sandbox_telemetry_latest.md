# sandbox_telemetry_parse — 2026-12-18 04:21:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5444934 lines=11813
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5309 |
| `process_role_sample` | 5309 |
| `store_fuse_start` | 1185 |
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
| `chromeBrowserPssKb` | {'int': 5309} |
| `chromeGpuPssKb` | {'int': 5309} |
| `chromeOtherPssKb` | {'int': 5309} |
| `chromeProcesses` | {'int': 5309} |
| `chromeProfiles` | {'int': 5309} |
| `chromeRendererMaxPssKb` | {'int': 5309} |
| `chromeRendererPssKb` | {'int': 5309} |
| `chromeRenderers` | {'int': 5309} |
| `chromeTabs` | {'int': 5309} |
| `chromeTabsProbedProfiles` | {'int': 5309} |
| `chromeUtilityPssKb` | {'int': 5309} |
| `desktopPssKb` | {'int': 5309} |
| `hostPssKb` | {'int': 5309} |
| `kind` | {'str': 5309} |
| `memAvailableKb` | {'int': 5309} |
| `memTotalKb` | {'int': 5309} |
| `otherPssKb` | {'int': 5309} |
| `processes` | {'int': 5309} |
| `pssFallbackProcesses` | {'int': 5309} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5309} |
| `boundedLogPssKb` | {'int': 5309} |
| `boxNodeOtherPssKb` | {'int': 5309} |
| `cookiePersistPssKb` | {'int': 5309} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5309} |
| `execDaemonWindowProcesses` | {'int': 5309} |
| `execDaemonWindowPssKb` | {'int': 5309} |
| `kind` | {'str': 5309} |
| `playwrightServerPssKb` | {'int': 5309} |
| `playwrightWorkerPssKb` | {'int': 5309} |
| `sandHostPssKb` | {'int': 5309} |
| `sessionSyncPssKb` | {'int': 5309} |
| `supervisorPssKb` | {'int': 5309} |
| `uaGovernorPssKb` | {'int': 5309} |
| `unrecognizedNodeProcesses` | {'int': 5309} |
| `unrecognizedNodePssKb` | {'int': 5309} |
| `webBotAuthPssKb` | {'int': 5309} |
| `windowRouterPssKb` | {'int': 5309} |
| `xfcePanelPssKb` | {'int': 5309} |
| `xvfbPssKb` | {'int': 5309} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1185} |
| `kind` | {'str': 1185} |
| `source` | {'str': 1185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5309 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
