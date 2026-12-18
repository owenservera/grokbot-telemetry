# sandbox_telemetry_parse — 2026-12-18 21:19:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6151825 lines=13351
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6000 |
| `process_role_sample` | 6000 |
| `store_fuse_start` | 1341 |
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
| `chromeBrowserPssKb` | {'int': 6000} |
| `chromeGpuPssKb` | {'int': 6000} |
| `chromeOtherPssKb` | {'int': 6000} |
| `chromeProcesses` | {'int': 6000} |
| `chromeProfiles` | {'int': 6000} |
| `chromeRendererMaxPssKb` | {'int': 6000} |
| `chromeRendererPssKb` | {'int': 6000} |
| `chromeRenderers` | {'int': 6000} |
| `chromeTabs` | {'int': 6000} |
| `chromeTabsProbedProfiles` | {'int': 6000} |
| `chromeUtilityPssKb` | {'int': 6000} |
| `desktopPssKb` | {'int': 6000} |
| `hostPssKb` | {'int': 6000} |
| `kind` | {'str': 6000} |
| `memAvailableKb` | {'int': 6000} |
| `memTotalKb` | {'int': 6000} |
| `otherPssKb` | {'int': 6000} |
| `processes` | {'int': 6000} |
| `pssFallbackProcesses` | {'int': 6000} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6000} |
| `boundedLogPssKb` | {'int': 6000} |
| `boxNodeOtherPssKb` | {'int': 6000} |
| `cookiePersistPssKb` | {'int': 6000} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6000} |
| `execDaemonWindowProcesses` | {'int': 6000} |
| `execDaemonWindowPssKb` | {'int': 6000} |
| `kind` | {'str': 6000} |
| `playwrightServerPssKb` | {'int': 6000} |
| `playwrightWorkerPssKb` | {'int': 6000} |
| `sandHostPssKb` | {'int': 6000} |
| `sessionSyncPssKb` | {'int': 6000} |
| `supervisorPssKb` | {'int': 6000} |
| `uaGovernorPssKb` | {'int': 6000} |
| `unrecognizedNodeProcesses` | {'int': 6000} |
| `unrecognizedNodePssKb` | {'int': 6000} |
| `webBotAuthPssKb` | {'int': 6000} |
| `windowRouterPssKb` | {'int': 6000} |
| `xfcePanelPssKb` | {'int': 6000} |
| `xvfbPssKb` | {'int': 6000} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1341} |
| `kind` | {'str': 1341} |
| `source` | {'str': 1341} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6000 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
