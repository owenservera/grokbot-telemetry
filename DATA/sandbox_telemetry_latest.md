# sandbox_telemetry_parse — 2026-12-16 05:07:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3305832 lines=7234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3223 |
| `process_role_sample` | 3223 |
| `store_fuse_start` | 778 |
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
| `chromeBrowserPssKb` | {'int': 3223} |
| `chromeGpuPssKb` | {'int': 3223} |
| `chromeOtherPssKb` | {'int': 3223} |
| `chromeProcesses` | {'int': 3223} |
| `chromeProfiles` | {'int': 3223} |
| `chromeRendererMaxPssKb` | {'int': 3223} |
| `chromeRendererPssKb` | {'int': 3223} |
| `chromeRenderers` | {'int': 3223} |
| `chromeTabs` | {'int': 3223} |
| `chromeTabsProbedProfiles` | {'int': 3223} |
| `chromeUtilityPssKb` | {'int': 3223} |
| `desktopPssKb` | {'int': 3223} |
| `hostPssKb` | {'int': 3223} |
| `kind` | {'str': 3223} |
| `memAvailableKb` | {'int': 3223} |
| `memTotalKb` | {'int': 3223} |
| `otherPssKb` | {'int': 3223} |
| `processes` | {'int': 3223} |
| `pssFallbackProcesses` | {'int': 3223} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3223} |
| `boundedLogPssKb` | {'int': 3223} |
| `boxNodeOtherPssKb` | {'int': 3223} |
| `cookiePersistPssKb` | {'int': 3223} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3223} |
| `execDaemonWindowProcesses` | {'int': 3223} |
| `execDaemonWindowPssKb` | {'int': 3223} |
| `kind` | {'str': 3223} |
| `playwrightServerPssKb` | {'int': 3223} |
| `playwrightWorkerPssKb` | {'int': 3223} |
| `sandHostPssKb` | {'int': 3223} |
| `sessionSyncPssKb` | {'int': 3223} |
| `supervisorPssKb` | {'int': 3223} |
| `uaGovernorPssKb` | {'int': 3223} |
| `unrecognizedNodeProcesses` | {'int': 3223} |
| `unrecognizedNodePssKb` | {'int': 3223} |
| `webBotAuthPssKb` | {'int': 3223} |
| `windowRouterPssKb` | {'int': 3223} |
| `xfcePanelPssKb` | {'int': 3223} |
| `xvfbPssKb` | {'int': 3223} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 778} |
| `kind` | {'str': 778} |
| `source` | {'str': 778} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3223 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
