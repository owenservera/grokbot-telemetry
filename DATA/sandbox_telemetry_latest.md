# sandbox_telemetry_parse — 2026-12-17 09:43:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4614288 lines=10027
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4499 |
| `process_role_sample` | 4499 |
| `store_fuse_start` | 1019 |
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
| `chromeBrowserPssKb` | {'int': 4499} |
| `chromeGpuPssKb` | {'int': 4499} |
| `chromeOtherPssKb` | {'int': 4499} |
| `chromeProcesses` | {'int': 4499} |
| `chromeProfiles` | {'int': 4499} |
| `chromeRendererMaxPssKb` | {'int': 4499} |
| `chromeRendererPssKb` | {'int': 4499} |
| `chromeRenderers` | {'int': 4499} |
| `chromeTabs` | {'int': 4499} |
| `chromeTabsProbedProfiles` | {'int': 4499} |
| `chromeUtilityPssKb` | {'int': 4499} |
| `desktopPssKb` | {'int': 4499} |
| `hostPssKb` | {'int': 4499} |
| `kind` | {'str': 4499} |
| `memAvailableKb` | {'int': 4499} |
| `memTotalKb` | {'int': 4499} |
| `otherPssKb` | {'int': 4499} |
| `processes` | {'int': 4499} |
| `pssFallbackProcesses` | {'int': 4499} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4499} |
| `boundedLogPssKb` | {'int': 4499} |
| `boxNodeOtherPssKb` | {'int': 4499} |
| `cookiePersistPssKb` | {'int': 4499} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4499} |
| `execDaemonWindowProcesses` | {'int': 4499} |
| `execDaemonWindowPssKb` | {'int': 4499} |
| `kind` | {'str': 4499} |
| `playwrightServerPssKb` | {'int': 4499} |
| `playwrightWorkerPssKb` | {'int': 4499} |
| `sandHostPssKb` | {'int': 4499} |
| `sessionSyncPssKb` | {'int': 4499} |
| `supervisorPssKb` | {'int': 4499} |
| `uaGovernorPssKb` | {'int': 4499} |
| `unrecognizedNodeProcesses` | {'int': 4499} |
| `unrecognizedNodePssKb` | {'int': 4499} |
| `webBotAuthPssKb` | {'int': 4499} |
| `windowRouterPssKb` | {'int': 4499} |
| `xfcePanelPssKb` | {'int': 4499} |
| `xvfbPssKb` | {'int': 4499} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1019} |
| `kind` | {'str': 1019} |
| `source` | {'str': 1019} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4499 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
