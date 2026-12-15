# sandbox_telemetry_parse — 2026-12-15 20:53:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2951232 lines=6468
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2878 |
| `process_role_sample` | 2878 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 2878} |
| `chromeGpuPssKb` | {'int': 2878} |
| `chromeOtherPssKb` | {'int': 2878} |
| `chromeProcesses` | {'int': 2878} |
| `chromeProfiles` | {'int': 2878} |
| `chromeRendererMaxPssKb` | {'int': 2878} |
| `chromeRendererPssKb` | {'int': 2878} |
| `chromeRenderers` | {'int': 2878} |
| `chromeTabs` | {'int': 2878} |
| `chromeTabsProbedProfiles` | {'int': 2878} |
| `chromeUtilityPssKb` | {'int': 2878} |
| `desktopPssKb` | {'int': 2878} |
| `hostPssKb` | {'int': 2878} |
| `kind` | {'str': 2878} |
| `memAvailableKb` | {'int': 2878} |
| `memTotalKb` | {'int': 2878} |
| `otherPssKb` | {'int': 2878} |
| `processes` | {'int': 2878} |
| `pssFallbackProcesses` | {'int': 2878} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2878} |
| `boundedLogPssKb` | {'int': 2878} |
| `boxNodeOtherPssKb` | {'int': 2878} |
| `cookiePersistPssKb` | {'int': 2878} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2878} |
| `execDaemonWindowProcesses` | {'int': 2878} |
| `execDaemonWindowPssKb` | {'int': 2878} |
| `kind` | {'str': 2878} |
| `playwrightServerPssKb` | {'int': 2878} |
| `playwrightWorkerPssKb` | {'int': 2878} |
| `sandHostPssKb` | {'int': 2878} |
| `sessionSyncPssKb` | {'int': 2878} |
| `supervisorPssKb` | {'int': 2878} |
| `uaGovernorPssKb` | {'int': 2878} |
| `unrecognizedNodeProcesses` | {'int': 2878} |
| `unrecognizedNodePssKb` | {'int': 2878} |
| `webBotAuthPssKb` | {'int': 2878} |
| `windowRouterPssKb` | {'int': 2878} |
| `xfcePanelPssKb` | {'int': 2878} |
| `xvfbPssKb` | {'int': 2878} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2878 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
