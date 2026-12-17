# sandbox_telemetry_parse — 2026-12-17 04:33:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4363168 lines=9492
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4254 |
| `process_role_sample` | 4254 |
| `store_fuse_start` | 974 |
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
| `chromeBrowserPssKb` | {'int': 4254} |
| `chromeGpuPssKb` | {'int': 4254} |
| `chromeOtherPssKb` | {'int': 4254} |
| `chromeProcesses` | {'int': 4254} |
| `chromeProfiles` | {'int': 4254} |
| `chromeRendererMaxPssKb` | {'int': 4254} |
| `chromeRendererPssKb` | {'int': 4254} |
| `chromeRenderers` | {'int': 4254} |
| `chromeTabs` | {'int': 4254} |
| `chromeTabsProbedProfiles` | {'int': 4254} |
| `chromeUtilityPssKb` | {'int': 4254} |
| `desktopPssKb` | {'int': 4254} |
| `hostPssKb` | {'int': 4254} |
| `kind` | {'str': 4254} |
| `memAvailableKb` | {'int': 4254} |
| `memTotalKb` | {'int': 4254} |
| `otherPssKb` | {'int': 4254} |
| `processes` | {'int': 4254} |
| `pssFallbackProcesses` | {'int': 4254} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4254} |
| `boundedLogPssKb` | {'int': 4254} |
| `boxNodeOtherPssKb` | {'int': 4254} |
| `cookiePersistPssKb` | {'int': 4254} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4254} |
| `execDaemonWindowProcesses` | {'int': 4254} |
| `execDaemonWindowPssKb` | {'int': 4254} |
| `kind` | {'str': 4254} |
| `playwrightServerPssKb` | {'int': 4254} |
| `playwrightWorkerPssKb` | {'int': 4254} |
| `sandHostPssKb` | {'int': 4254} |
| `sessionSyncPssKb` | {'int': 4254} |
| `supervisorPssKb` | {'int': 4254} |
| `uaGovernorPssKb` | {'int': 4254} |
| `unrecognizedNodeProcesses` | {'int': 4254} |
| `unrecognizedNodePssKb` | {'int': 4254} |
| `webBotAuthPssKb` | {'int': 4254} |
| `windowRouterPssKb` | {'int': 4254} |
| `xfcePanelPssKb` | {'int': 4254} |
| `xvfbPssKb` | {'int': 4254} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 974} |
| `kind` | {'str': 974} |
| `source` | {'str': 974} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4254 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
