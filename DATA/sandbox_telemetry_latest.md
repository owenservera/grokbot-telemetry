# sandbox_telemetry_parse — 2026-12-18 13:43:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5848543 lines=12686
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5704 |
| `process_role_sample` | 5704 |
| `store_fuse_start` | 1268 |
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
| `chromeBrowserPssKb` | {'int': 5704} |
| `chromeGpuPssKb` | {'int': 5704} |
| `chromeOtherPssKb` | {'int': 5704} |
| `chromeProcesses` | {'int': 5704} |
| `chromeProfiles` | {'int': 5704} |
| `chromeRendererMaxPssKb` | {'int': 5704} |
| `chromeRendererPssKb` | {'int': 5704} |
| `chromeRenderers` | {'int': 5704} |
| `chromeTabs` | {'int': 5704} |
| `chromeTabsProbedProfiles` | {'int': 5704} |
| `chromeUtilityPssKb` | {'int': 5704} |
| `desktopPssKb` | {'int': 5704} |
| `hostPssKb` | {'int': 5704} |
| `kind` | {'str': 5704} |
| `memAvailableKb` | {'int': 5704} |
| `memTotalKb` | {'int': 5704} |
| `otherPssKb` | {'int': 5704} |
| `processes` | {'int': 5704} |
| `pssFallbackProcesses` | {'int': 5704} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5704} |
| `boundedLogPssKb` | {'int': 5704} |
| `boxNodeOtherPssKb` | {'int': 5704} |
| `cookiePersistPssKb` | {'int': 5704} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5704} |
| `execDaemonWindowProcesses` | {'int': 5704} |
| `execDaemonWindowPssKb` | {'int': 5704} |
| `kind` | {'str': 5704} |
| `playwrightServerPssKb` | {'int': 5704} |
| `playwrightWorkerPssKb` | {'int': 5704} |
| `sandHostPssKb` | {'int': 5704} |
| `sessionSyncPssKb` | {'int': 5704} |
| `supervisorPssKb` | {'int': 5704} |
| `uaGovernorPssKb` | {'int': 5704} |
| `unrecognizedNodeProcesses` | {'int': 5704} |
| `unrecognizedNodePssKb` | {'int': 5704} |
| `webBotAuthPssKb` | {'int': 5704} |
| `windowRouterPssKb` | {'int': 5704} |
| `xfcePanelPssKb` | {'int': 5704} |
| `xvfbPssKb` | {'int': 5704} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1268} |
| `kind` | {'str': 1268} |
| `source` | {'str': 1268} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5704 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
