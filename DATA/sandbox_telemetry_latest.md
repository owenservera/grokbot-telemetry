# sandbox_telemetry_parse — 2026-12-25 00:18:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8417055 lines=18554
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8184 |
| `process_role_sample` | 8183 |
| `store_fuse_start` | 2173 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 8184} |
| `chromeGpuPssKb` | {'int': 8184} |
| `chromeOtherPssKb` | {'int': 8184} |
| `chromeProcesses` | {'int': 8184} |
| `chromeProfiles` | {'int': 8184} |
| `chromeRendererMaxPssKb` | {'int': 8184} |
| `chromeRendererPssKb` | {'int': 8184} |
| `chromeRenderers` | {'int': 8184} |
| `chromeTabs` | {'int': 8184} |
| `chromeTabsProbedProfiles` | {'int': 8184} |
| `chromeUtilityPssKb` | {'int': 8184} |
| `desktopPssKb` | {'int': 8184} |
| `hostPssKb` | {'int': 8184} |
| `kind` | {'str': 8184} |
| `memAvailableKb` | {'int': 8184} |
| `memTotalKb` | {'int': 8184} |
| `otherPssKb` | {'int': 8184} |
| `processes` | {'int': 8184} |
| `pssFallbackProcesses` | {'int': 8184} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8183} |
| `boundedLogPssKb` | {'int': 8183} |
| `boxNodeOtherPssKb` | {'int': 8183} |
| `cookiePersistPssKb` | {'int': 8183} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8183} |
| `execDaemonWindowProcesses` | {'int': 8183} |
| `execDaemonWindowPssKb` | {'int': 8183} |
| `kind` | {'str': 8183} |
| `playwrightServerPssKb` | {'int': 8183} |
| `playwrightWorkerPssKb` | {'int': 8183} |
| `sandHostPssKb` | {'int': 8183} |
| `sessionSyncPssKb` | {'int': 8183} |
| `supervisorPssKb` | {'int': 8183} |
| `uaGovernorPssKb` | {'int': 8183} |
| `unrecognizedNodeProcesses` | {'int': 8183} |
| `unrecognizedNodePssKb` | {'int': 8183} |
| `webBotAuthPssKb` | {'int': 8183} |
| `windowRouterPssKb` | {'int': 8183} |
| `xfcePanelPssKb` | {'int': 8183} |
| `xvfbPssKb` | {'int': 8183} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 2173} |
| `kind` | {'str': 2173} |
| `source` | {'str': 2173} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8183 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
