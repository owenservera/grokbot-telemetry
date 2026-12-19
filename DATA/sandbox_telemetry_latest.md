# sandbox_telemetry_parse — 2026-12-19 03:54:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6444741 lines=13982
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6287 |
| `process_role_sample` | 6287 |
| `store_fuse_start` | 1398 |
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
| `chromeBrowserPssKb` | {'int': 6287} |
| `chromeGpuPssKb` | {'int': 6287} |
| `chromeOtherPssKb` | {'int': 6287} |
| `chromeProcesses` | {'int': 6287} |
| `chromeProfiles` | {'int': 6287} |
| `chromeRendererMaxPssKb` | {'int': 6287} |
| `chromeRendererPssKb` | {'int': 6287} |
| `chromeRenderers` | {'int': 6287} |
| `chromeTabs` | {'int': 6287} |
| `chromeTabsProbedProfiles` | {'int': 6287} |
| `chromeUtilityPssKb` | {'int': 6287} |
| `desktopPssKb` | {'int': 6287} |
| `hostPssKb` | {'int': 6287} |
| `kind` | {'str': 6287} |
| `memAvailableKb` | {'int': 6287} |
| `memTotalKb` | {'int': 6287} |
| `otherPssKb` | {'int': 6287} |
| `processes` | {'int': 6287} |
| `pssFallbackProcesses` | {'int': 6287} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6287} |
| `boundedLogPssKb` | {'int': 6287} |
| `boxNodeOtherPssKb` | {'int': 6287} |
| `cookiePersistPssKb` | {'int': 6287} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6287} |
| `execDaemonWindowProcesses` | {'int': 6287} |
| `execDaemonWindowPssKb` | {'int': 6287} |
| `kind` | {'str': 6287} |
| `playwrightServerPssKb` | {'int': 6287} |
| `playwrightWorkerPssKb` | {'int': 6287} |
| `sandHostPssKb` | {'int': 6287} |
| `sessionSyncPssKb` | {'int': 6287} |
| `supervisorPssKb` | {'int': 6287} |
| `uaGovernorPssKb` | {'int': 6287} |
| `unrecognizedNodeProcesses` | {'int': 6287} |
| `unrecognizedNodePssKb` | {'int': 6287} |
| `webBotAuthPssKb` | {'int': 6287} |
| `windowRouterPssKb` | {'int': 6287} |
| `xfcePanelPssKb` | {'int': 6287} |
| `xvfbPssKb` | {'int': 6287} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1398} |
| `kind` | {'str': 1398} |
| `source` | {'str': 1398} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6287 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
