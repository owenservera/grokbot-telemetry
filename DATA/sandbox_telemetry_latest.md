# sandbox_telemetry_parse — 2026-12-18 14:14:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5866095 lines=12726
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5721 |
| `process_role_sample` | 5721 |
| `store_fuse_start` | 1274 |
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
| `chromeBrowserPssKb` | {'int': 5721} |
| `chromeGpuPssKb` | {'int': 5721} |
| `chromeOtherPssKb` | {'int': 5721} |
| `chromeProcesses` | {'int': 5721} |
| `chromeProfiles` | {'int': 5721} |
| `chromeRendererMaxPssKb` | {'int': 5721} |
| `chromeRendererPssKb` | {'int': 5721} |
| `chromeRenderers` | {'int': 5721} |
| `chromeTabs` | {'int': 5721} |
| `chromeTabsProbedProfiles` | {'int': 5721} |
| `chromeUtilityPssKb` | {'int': 5721} |
| `desktopPssKb` | {'int': 5721} |
| `hostPssKb` | {'int': 5721} |
| `kind` | {'str': 5721} |
| `memAvailableKb` | {'int': 5721} |
| `memTotalKb` | {'int': 5721} |
| `otherPssKb` | {'int': 5721} |
| `processes` | {'int': 5721} |
| `pssFallbackProcesses` | {'int': 5721} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5721} |
| `boundedLogPssKb` | {'int': 5721} |
| `boxNodeOtherPssKb` | {'int': 5721} |
| `cookiePersistPssKb` | {'int': 5721} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5721} |
| `execDaemonWindowProcesses` | {'int': 5721} |
| `execDaemonWindowPssKb` | {'int': 5721} |
| `kind` | {'str': 5721} |
| `playwrightServerPssKb` | {'int': 5721} |
| `playwrightWorkerPssKb` | {'int': 5721} |
| `sandHostPssKb` | {'int': 5721} |
| `sessionSyncPssKb` | {'int': 5721} |
| `supervisorPssKb` | {'int': 5721} |
| `uaGovernorPssKb` | {'int': 5721} |
| `unrecognizedNodeProcesses` | {'int': 5721} |
| `unrecognizedNodePssKb` | {'int': 5721} |
| `webBotAuthPssKb` | {'int': 5721} |
| `windowRouterPssKb` | {'int': 5721} |
| `xfcePanelPssKb` | {'int': 5721} |
| `xvfbPssKb` | {'int': 5721} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1274} |
| `kind` | {'str': 1274} |
| `source` | {'str': 1274} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5721 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
