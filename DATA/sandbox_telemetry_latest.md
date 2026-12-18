# sandbox_telemetry_parse — 2026-12-18 15:06:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5896721 lines=12792
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5751 |
| `process_role_sample` | 5751 |
| `store_fuse_start` | 1280 |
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
| `chromeBrowserPssKb` | {'int': 5751} |
| `chromeGpuPssKb` | {'int': 5751} |
| `chromeOtherPssKb` | {'int': 5751} |
| `chromeProcesses` | {'int': 5751} |
| `chromeProfiles` | {'int': 5751} |
| `chromeRendererMaxPssKb` | {'int': 5751} |
| `chromeRendererPssKb` | {'int': 5751} |
| `chromeRenderers` | {'int': 5751} |
| `chromeTabs` | {'int': 5751} |
| `chromeTabsProbedProfiles` | {'int': 5751} |
| `chromeUtilityPssKb` | {'int': 5751} |
| `desktopPssKb` | {'int': 5751} |
| `hostPssKb` | {'int': 5751} |
| `kind` | {'str': 5751} |
| `memAvailableKb` | {'int': 5751} |
| `memTotalKb` | {'int': 5751} |
| `otherPssKb` | {'int': 5751} |
| `processes` | {'int': 5751} |
| `pssFallbackProcesses` | {'int': 5751} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5751} |
| `boundedLogPssKb` | {'int': 5751} |
| `boxNodeOtherPssKb` | {'int': 5751} |
| `cookiePersistPssKb` | {'int': 5751} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5751} |
| `execDaemonWindowProcesses` | {'int': 5751} |
| `execDaemonWindowPssKb` | {'int': 5751} |
| `kind` | {'str': 5751} |
| `playwrightServerPssKb` | {'int': 5751} |
| `playwrightWorkerPssKb` | {'int': 5751} |
| `sandHostPssKb` | {'int': 5751} |
| `sessionSyncPssKb` | {'int': 5751} |
| `supervisorPssKb` | {'int': 5751} |
| `uaGovernorPssKb` | {'int': 5751} |
| `unrecognizedNodeProcesses` | {'int': 5751} |
| `unrecognizedNodePssKb` | {'int': 5751} |
| `webBotAuthPssKb` | {'int': 5751} |
| `windowRouterPssKb` | {'int': 5751} |
| `xfcePanelPssKb` | {'int': 5751} |
| `xvfbPssKb` | {'int': 5751} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1280} |
| `kind` | {'str': 1280} |
| `source` | {'str': 1280} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5751 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
