# sandbox_telemetry_parse — 2026-12-22 22:50:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7967464 lines=17289
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7772 |
| `process_role_sample` | 7772 |
| `store_fuse_start` | 1733 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7772} |
| `chromeGpuPssKb` | {'int': 7772} |
| `chromeOtherPssKb` | {'int': 7772} |
| `chromeProcesses` | {'int': 7772} |
| `chromeProfiles` | {'int': 7772} |
| `chromeRendererMaxPssKb` | {'int': 7772} |
| `chromeRendererPssKb` | {'int': 7772} |
| `chromeRenderers` | {'int': 7772} |
| `chromeTabs` | {'int': 7772} |
| `chromeTabsProbedProfiles` | {'int': 7772} |
| `chromeUtilityPssKb` | {'int': 7772} |
| `desktopPssKb` | {'int': 7772} |
| `hostPssKb` | {'int': 7772} |
| `kind` | {'str': 7772} |
| `memAvailableKb` | {'int': 7772} |
| `memTotalKb` | {'int': 7772} |
| `otherPssKb` | {'int': 7772} |
| `processes` | {'int': 7772} |
| `pssFallbackProcesses` | {'int': 7772} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7772} |
| `boundedLogPssKb` | {'int': 7772} |
| `boxNodeOtherPssKb` | {'int': 7772} |
| `cookiePersistPssKb` | {'int': 7772} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7772} |
| `execDaemonWindowProcesses` | {'int': 7772} |
| `execDaemonWindowPssKb` | {'int': 7772} |
| `kind` | {'str': 7772} |
| `playwrightServerPssKb` | {'int': 7772} |
| `playwrightWorkerPssKb` | {'int': 7772} |
| `sandHostPssKb` | {'int': 7772} |
| `sessionSyncPssKb` | {'int': 7772} |
| `supervisorPssKb` | {'int': 7772} |
| `uaGovernorPssKb` | {'int': 7772} |
| `unrecognizedNodeProcesses` | {'int': 7772} |
| `unrecognizedNodePssKb` | {'int': 7772} |
| `webBotAuthPssKb` | {'int': 7772} |
| `windowRouterPssKb` | {'int': 7772} |
| `xfcePanelPssKb` | {'int': 7772} |
| `xvfbPssKb` | {'int': 7772} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1733} |
| `kind` | {'str': 1733} |
| `source` | {'str': 1733} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7772 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
