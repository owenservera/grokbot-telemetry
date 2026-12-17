# sandbox_telemetry_parse — 2026-12-17 09:53:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4617471 lines=10035
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4502 |
| `process_role_sample` | 4502 |
| `store_fuse_start` | 1021 |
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
| `chromeBrowserPssKb` | {'int': 4502} |
| `chromeGpuPssKb` | {'int': 4502} |
| `chromeOtherPssKb` | {'int': 4502} |
| `chromeProcesses` | {'int': 4502} |
| `chromeProfiles` | {'int': 4502} |
| `chromeRendererMaxPssKb` | {'int': 4502} |
| `chromeRendererPssKb` | {'int': 4502} |
| `chromeRenderers` | {'int': 4502} |
| `chromeTabs` | {'int': 4502} |
| `chromeTabsProbedProfiles` | {'int': 4502} |
| `chromeUtilityPssKb` | {'int': 4502} |
| `desktopPssKb` | {'int': 4502} |
| `hostPssKb` | {'int': 4502} |
| `kind` | {'str': 4502} |
| `memAvailableKb` | {'int': 4502} |
| `memTotalKb` | {'int': 4502} |
| `otherPssKb` | {'int': 4502} |
| `processes` | {'int': 4502} |
| `pssFallbackProcesses` | {'int': 4502} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4502} |
| `boundedLogPssKb` | {'int': 4502} |
| `boxNodeOtherPssKb` | {'int': 4502} |
| `cookiePersistPssKb` | {'int': 4502} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4502} |
| `execDaemonWindowProcesses` | {'int': 4502} |
| `execDaemonWindowPssKb` | {'int': 4502} |
| `kind` | {'str': 4502} |
| `playwrightServerPssKb` | {'int': 4502} |
| `playwrightWorkerPssKb` | {'int': 4502} |
| `sandHostPssKb` | {'int': 4502} |
| `sessionSyncPssKb` | {'int': 4502} |
| `supervisorPssKb` | {'int': 4502} |
| `uaGovernorPssKb` | {'int': 4502} |
| `unrecognizedNodeProcesses` | {'int': 4502} |
| `unrecognizedNodePssKb` | {'int': 4502} |
| `webBotAuthPssKb` | {'int': 4502} |
| `windowRouterPssKb` | {'int': 4502} |
| `xfcePanelPssKb` | {'int': 4502} |
| `xvfbPssKb` | {'int': 4502} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1021} |
| `kind` | {'str': 1021} |
| `source` | {'str': 1021} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4502 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
