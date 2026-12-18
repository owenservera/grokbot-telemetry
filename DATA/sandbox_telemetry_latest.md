# sandbox_telemetry_parse — 2026-12-18 19:36:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6085405 lines=13207
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5935 |
| `process_role_sample` | 5935 |
| `store_fuse_start` | 1327 |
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
| `chromeBrowserPssKb` | {'int': 5935} |
| `chromeGpuPssKb` | {'int': 5935} |
| `chromeOtherPssKb` | {'int': 5935} |
| `chromeProcesses` | {'int': 5935} |
| `chromeProfiles` | {'int': 5935} |
| `chromeRendererMaxPssKb` | {'int': 5935} |
| `chromeRendererPssKb` | {'int': 5935} |
| `chromeRenderers` | {'int': 5935} |
| `chromeTabs` | {'int': 5935} |
| `chromeTabsProbedProfiles` | {'int': 5935} |
| `chromeUtilityPssKb` | {'int': 5935} |
| `desktopPssKb` | {'int': 5935} |
| `hostPssKb` | {'int': 5935} |
| `kind` | {'str': 5935} |
| `memAvailableKb` | {'int': 5935} |
| `memTotalKb` | {'int': 5935} |
| `otherPssKb` | {'int': 5935} |
| `processes` | {'int': 5935} |
| `pssFallbackProcesses` | {'int': 5935} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5935} |
| `boundedLogPssKb` | {'int': 5935} |
| `boxNodeOtherPssKb` | {'int': 5935} |
| `cookiePersistPssKb` | {'int': 5935} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5935} |
| `execDaemonWindowProcesses` | {'int': 5935} |
| `execDaemonWindowPssKb` | {'int': 5935} |
| `kind` | {'str': 5935} |
| `playwrightServerPssKb` | {'int': 5935} |
| `playwrightWorkerPssKb` | {'int': 5935} |
| `sandHostPssKb` | {'int': 5935} |
| `sessionSyncPssKb` | {'int': 5935} |
| `supervisorPssKb` | {'int': 5935} |
| `uaGovernorPssKb` | {'int': 5935} |
| `unrecognizedNodeProcesses` | {'int': 5935} |
| `unrecognizedNodePssKb` | {'int': 5935} |
| `webBotAuthPssKb` | {'int': 5935} |
| `windowRouterPssKb` | {'int': 5935} |
| `xfcePanelPssKb` | {'int': 5935} |
| `xvfbPssKb` | {'int': 5935} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1327} |
| `kind` | {'str': 1327} |
| `source` | {'str': 1327} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5935 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
