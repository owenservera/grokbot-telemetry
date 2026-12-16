# sandbox_telemetry_parse — 2026-12-16 04:33:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3288187 lines=7194
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3206 |
| `process_role_sample` | 3206 |
| `store_fuse_start` | 772 |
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
| `chromeBrowserPssKb` | {'int': 3206} |
| `chromeGpuPssKb` | {'int': 3206} |
| `chromeOtherPssKb` | {'int': 3206} |
| `chromeProcesses` | {'int': 3206} |
| `chromeProfiles` | {'int': 3206} |
| `chromeRendererMaxPssKb` | {'int': 3206} |
| `chromeRendererPssKb` | {'int': 3206} |
| `chromeRenderers` | {'int': 3206} |
| `chromeTabs` | {'int': 3206} |
| `chromeTabsProbedProfiles` | {'int': 3206} |
| `chromeUtilityPssKb` | {'int': 3206} |
| `desktopPssKb` | {'int': 3206} |
| `hostPssKb` | {'int': 3206} |
| `kind` | {'str': 3206} |
| `memAvailableKb` | {'int': 3206} |
| `memTotalKb` | {'int': 3206} |
| `otherPssKb` | {'int': 3206} |
| `processes` | {'int': 3206} |
| `pssFallbackProcesses` | {'int': 3206} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3206} |
| `boundedLogPssKb` | {'int': 3206} |
| `boxNodeOtherPssKb` | {'int': 3206} |
| `cookiePersistPssKb` | {'int': 3206} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3206} |
| `execDaemonWindowProcesses` | {'int': 3206} |
| `execDaemonWindowPssKb` | {'int': 3206} |
| `kind` | {'str': 3206} |
| `playwrightServerPssKb` | {'int': 3206} |
| `playwrightWorkerPssKb` | {'int': 3206} |
| `sandHostPssKb` | {'int': 3206} |
| `sessionSyncPssKb` | {'int': 3206} |
| `supervisorPssKb` | {'int': 3206} |
| `uaGovernorPssKb` | {'int': 3206} |
| `unrecognizedNodeProcesses` | {'int': 3206} |
| `unrecognizedNodePssKb` | {'int': 3206} |
| `webBotAuthPssKb` | {'int': 3206} |
| `windowRouterPssKb` | {'int': 3206} |
| `xfcePanelPssKb` | {'int': 3206} |
| `xvfbPssKb` | {'int': 3206} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 772} |
| `kind` | {'str': 772} |
| `source` | {'str': 772} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3206 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
