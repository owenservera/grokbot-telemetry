# sandbox_telemetry_parse — 2026-12-23 02:51:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8134192 lines=17652
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7934 |
| `process_role_sample` | 7934 |
| `store_fuse_start` | 1772 |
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
| `chromeBrowserPssKb` | {'int': 7934} |
| `chromeGpuPssKb` | {'int': 7934} |
| `chromeOtherPssKb` | {'int': 7934} |
| `chromeProcesses` | {'int': 7934} |
| `chromeProfiles` | {'int': 7934} |
| `chromeRendererMaxPssKb` | {'int': 7934} |
| `chromeRendererPssKb` | {'int': 7934} |
| `chromeRenderers` | {'int': 7934} |
| `chromeTabs` | {'int': 7934} |
| `chromeTabsProbedProfiles` | {'int': 7934} |
| `chromeUtilityPssKb` | {'int': 7934} |
| `desktopPssKb` | {'int': 7934} |
| `hostPssKb` | {'int': 7934} |
| `kind` | {'str': 7934} |
| `memAvailableKb` | {'int': 7934} |
| `memTotalKb` | {'int': 7934} |
| `otherPssKb` | {'int': 7934} |
| `processes` | {'int': 7934} |
| `pssFallbackProcesses` | {'int': 7934} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7934} |
| `boundedLogPssKb` | {'int': 7934} |
| `boxNodeOtherPssKb` | {'int': 7934} |
| `cookiePersistPssKb` | {'int': 7934} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7934} |
| `execDaemonWindowProcesses` | {'int': 7934} |
| `execDaemonWindowPssKb` | {'int': 7934} |
| `kind` | {'str': 7934} |
| `playwrightServerPssKb` | {'int': 7934} |
| `playwrightWorkerPssKb` | {'int': 7934} |
| `sandHostPssKb` | {'int': 7934} |
| `sessionSyncPssKb` | {'int': 7934} |
| `supervisorPssKb` | {'int': 7934} |
| `uaGovernorPssKb` | {'int': 7934} |
| `unrecognizedNodeProcesses` | {'int': 7934} |
| `unrecognizedNodePssKb` | {'int': 7934} |
| `webBotAuthPssKb` | {'int': 7934} |
| `windowRouterPssKb` | {'int': 7934} |
| `xfcePanelPssKb` | {'int': 7934} |
| `xvfbPssKb` | {'int': 7934} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1772} |
| `kind` | {'str': 1772} |
| `source` | {'str': 1772} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7934 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
