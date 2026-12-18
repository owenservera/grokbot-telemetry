# sandbox_telemetry_parse — 2026-12-18 02:25:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5357163 lines=11624
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5223 |
| `process_role_sample` | 5223 |
| `store_fuse_start` | 1168 |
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
| `chromeBrowserPssKb` | {'int': 5223} |
| `chromeGpuPssKb` | {'int': 5223} |
| `chromeOtherPssKb` | {'int': 5223} |
| `chromeProcesses` | {'int': 5223} |
| `chromeProfiles` | {'int': 5223} |
| `chromeRendererMaxPssKb` | {'int': 5223} |
| `chromeRendererPssKb` | {'int': 5223} |
| `chromeRenderers` | {'int': 5223} |
| `chromeTabs` | {'int': 5223} |
| `chromeTabsProbedProfiles` | {'int': 5223} |
| `chromeUtilityPssKb` | {'int': 5223} |
| `desktopPssKb` | {'int': 5223} |
| `hostPssKb` | {'int': 5223} |
| `kind` | {'str': 5223} |
| `memAvailableKb` | {'int': 5223} |
| `memTotalKb` | {'int': 5223} |
| `otherPssKb` | {'int': 5223} |
| `processes` | {'int': 5223} |
| `pssFallbackProcesses` | {'int': 5223} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5223} |
| `boundedLogPssKb` | {'int': 5223} |
| `boxNodeOtherPssKb` | {'int': 5223} |
| `cookiePersistPssKb` | {'int': 5223} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5223} |
| `execDaemonWindowProcesses` | {'int': 5223} |
| `execDaemonWindowPssKb` | {'int': 5223} |
| `kind` | {'str': 5223} |
| `playwrightServerPssKb` | {'int': 5223} |
| `playwrightWorkerPssKb` | {'int': 5223} |
| `sandHostPssKb` | {'int': 5223} |
| `sessionSyncPssKb` | {'int': 5223} |
| `supervisorPssKb` | {'int': 5223} |
| `uaGovernorPssKb` | {'int': 5223} |
| `unrecognizedNodeProcesses` | {'int': 5223} |
| `unrecognizedNodePssKb` | {'int': 5223} |
| `webBotAuthPssKb` | {'int': 5223} |
| `windowRouterPssKb` | {'int': 5223} |
| `xfcePanelPssKb` | {'int': 5223} |
| `xvfbPssKb` | {'int': 5223} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1168} |
| `kind` | {'str': 1168} |
| `source` | {'str': 1168} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5223 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
