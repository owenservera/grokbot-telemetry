# sandbox_telemetry_parse — 2026-12-19 03:20:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6419221 lines=13927
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6262 |
| `process_role_sample` | 6262 |
| `store_fuse_start` | 1393 |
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
| `chromeBrowserPssKb` | {'int': 6262} |
| `chromeGpuPssKb` | {'int': 6262} |
| `chromeOtherPssKb` | {'int': 6262} |
| `chromeProcesses` | {'int': 6262} |
| `chromeProfiles` | {'int': 6262} |
| `chromeRendererMaxPssKb` | {'int': 6262} |
| `chromeRendererPssKb` | {'int': 6262} |
| `chromeRenderers` | {'int': 6262} |
| `chromeTabs` | {'int': 6262} |
| `chromeTabsProbedProfiles` | {'int': 6262} |
| `chromeUtilityPssKb` | {'int': 6262} |
| `desktopPssKb` | {'int': 6262} |
| `hostPssKb` | {'int': 6262} |
| `kind` | {'str': 6262} |
| `memAvailableKb` | {'int': 6262} |
| `memTotalKb` | {'int': 6262} |
| `otherPssKb` | {'int': 6262} |
| `processes` | {'int': 6262} |
| `pssFallbackProcesses` | {'int': 6262} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6262} |
| `boundedLogPssKb` | {'int': 6262} |
| `boxNodeOtherPssKb` | {'int': 6262} |
| `cookiePersistPssKb` | {'int': 6262} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6262} |
| `execDaemonWindowProcesses` | {'int': 6262} |
| `execDaemonWindowPssKb` | {'int': 6262} |
| `kind` | {'str': 6262} |
| `playwrightServerPssKb` | {'int': 6262} |
| `playwrightWorkerPssKb` | {'int': 6262} |
| `sandHostPssKb` | {'int': 6262} |
| `sessionSyncPssKb` | {'int': 6262} |
| `supervisorPssKb` | {'int': 6262} |
| `uaGovernorPssKb` | {'int': 6262} |
| `unrecognizedNodeProcesses` | {'int': 6262} |
| `unrecognizedNodePssKb` | {'int': 6262} |
| `webBotAuthPssKb` | {'int': 6262} |
| `windowRouterPssKb` | {'int': 6262} |
| `xfcePanelPssKb` | {'int': 6262} |
| `xvfbPssKb` | {'int': 6262} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1393} |
| `kind` | {'str': 1393} |
| `source` | {'str': 1393} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6262 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
