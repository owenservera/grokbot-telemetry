# sandbox_telemetry_parse — 2026-12-18 01:50:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5334585 lines=11574
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5201 |
| `process_role_sample` | 5201 |
| `store_fuse_start` | 1162 |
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
| `chromeBrowserPssKb` | {'int': 5201} |
| `chromeGpuPssKb` | {'int': 5201} |
| `chromeOtherPssKb` | {'int': 5201} |
| `chromeProcesses` | {'int': 5201} |
| `chromeProfiles` | {'int': 5201} |
| `chromeRendererMaxPssKb` | {'int': 5201} |
| `chromeRendererPssKb` | {'int': 5201} |
| `chromeRenderers` | {'int': 5201} |
| `chromeTabs` | {'int': 5201} |
| `chromeTabsProbedProfiles` | {'int': 5201} |
| `chromeUtilityPssKb` | {'int': 5201} |
| `desktopPssKb` | {'int': 5201} |
| `hostPssKb` | {'int': 5201} |
| `kind` | {'str': 5201} |
| `memAvailableKb` | {'int': 5201} |
| `memTotalKb` | {'int': 5201} |
| `otherPssKb` | {'int': 5201} |
| `processes` | {'int': 5201} |
| `pssFallbackProcesses` | {'int': 5201} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5201} |
| `boundedLogPssKb` | {'int': 5201} |
| `boxNodeOtherPssKb` | {'int': 5201} |
| `cookiePersistPssKb` | {'int': 5201} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5201} |
| `execDaemonWindowProcesses` | {'int': 5201} |
| `execDaemonWindowPssKb` | {'int': 5201} |
| `kind` | {'str': 5201} |
| `playwrightServerPssKb` | {'int': 5201} |
| `playwrightWorkerPssKb` | {'int': 5201} |
| `sandHostPssKb` | {'int': 5201} |
| `sessionSyncPssKb` | {'int': 5201} |
| `supervisorPssKb` | {'int': 5201} |
| `uaGovernorPssKb` | {'int': 5201} |
| `unrecognizedNodeProcesses` | {'int': 5201} |
| `unrecognizedNodePssKb` | {'int': 5201} |
| `webBotAuthPssKb` | {'int': 5201} |
| `windowRouterPssKb` | {'int': 5201} |
| `xfcePanelPssKb` | {'int': 5201} |
| `xvfbPssKb` | {'int': 5201} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1162} |
| `kind` | {'str': 1162} |
| `source` | {'str': 1162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5201 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
