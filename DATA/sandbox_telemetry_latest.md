# sandbox_telemetry_parse — 2026-12-19 06:18:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6544012 lines=14199
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6384 |
| `process_role_sample` | 6384 |
| `store_fuse_start` | 1421 |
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
| `chromeBrowserPssKb` | {'int': 6384} |
| `chromeGpuPssKb` | {'int': 6384} |
| `chromeOtherPssKb` | {'int': 6384} |
| `chromeProcesses` | {'int': 6384} |
| `chromeProfiles` | {'int': 6384} |
| `chromeRendererMaxPssKb` | {'int': 6384} |
| `chromeRendererPssKb` | {'int': 6384} |
| `chromeRenderers` | {'int': 6384} |
| `chromeTabs` | {'int': 6384} |
| `chromeTabsProbedProfiles` | {'int': 6384} |
| `chromeUtilityPssKb` | {'int': 6384} |
| `desktopPssKb` | {'int': 6384} |
| `hostPssKb` | {'int': 6384} |
| `kind` | {'str': 6384} |
| `memAvailableKb` | {'int': 6384} |
| `memTotalKb` | {'int': 6384} |
| `otherPssKb` | {'int': 6384} |
| `processes` | {'int': 6384} |
| `pssFallbackProcesses` | {'int': 6384} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6384} |
| `boundedLogPssKb` | {'int': 6384} |
| `boxNodeOtherPssKb` | {'int': 6384} |
| `cookiePersistPssKb` | {'int': 6384} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6384} |
| `execDaemonWindowProcesses` | {'int': 6384} |
| `execDaemonWindowPssKb` | {'int': 6384} |
| `kind` | {'str': 6384} |
| `playwrightServerPssKb` | {'int': 6384} |
| `playwrightWorkerPssKb` | {'int': 6384} |
| `sandHostPssKb` | {'int': 6384} |
| `sessionSyncPssKb` | {'int': 6384} |
| `supervisorPssKb` | {'int': 6384} |
| `uaGovernorPssKb` | {'int': 6384} |
| `unrecognizedNodeProcesses` | {'int': 6384} |
| `unrecognizedNodePssKb` | {'int': 6384} |
| `webBotAuthPssKb` | {'int': 6384} |
| `windowRouterPssKb` | {'int': 6384} |
| `xfcePanelPssKb` | {'int': 6384} |
| `xvfbPssKb` | {'int': 6384} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1421} |
| `kind` | {'str': 1421} |
| `source` | {'str': 1421} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6384 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
