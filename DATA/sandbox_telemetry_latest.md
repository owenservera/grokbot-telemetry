# sandbox_telemetry_parse — 2026-12-18 04:03:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5429697 lines=11781
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5294 |
| `process_role_sample` | 5294 |
| `store_fuse_start` | 1183 |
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
| `chromeBrowserPssKb` | {'int': 5294} |
| `chromeGpuPssKb` | {'int': 5294} |
| `chromeOtherPssKb` | {'int': 5294} |
| `chromeProcesses` | {'int': 5294} |
| `chromeProfiles` | {'int': 5294} |
| `chromeRendererMaxPssKb` | {'int': 5294} |
| `chromeRendererPssKb` | {'int': 5294} |
| `chromeRenderers` | {'int': 5294} |
| `chromeTabs` | {'int': 5294} |
| `chromeTabsProbedProfiles` | {'int': 5294} |
| `chromeUtilityPssKb` | {'int': 5294} |
| `desktopPssKb` | {'int': 5294} |
| `hostPssKb` | {'int': 5294} |
| `kind` | {'str': 5294} |
| `memAvailableKb` | {'int': 5294} |
| `memTotalKb` | {'int': 5294} |
| `otherPssKb` | {'int': 5294} |
| `processes` | {'int': 5294} |
| `pssFallbackProcesses` | {'int': 5294} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5294} |
| `boundedLogPssKb` | {'int': 5294} |
| `boxNodeOtherPssKb` | {'int': 5294} |
| `cookiePersistPssKb` | {'int': 5294} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5294} |
| `execDaemonWindowProcesses` | {'int': 5294} |
| `execDaemonWindowPssKb` | {'int': 5294} |
| `kind` | {'str': 5294} |
| `playwrightServerPssKb` | {'int': 5294} |
| `playwrightWorkerPssKb` | {'int': 5294} |
| `sandHostPssKb` | {'int': 5294} |
| `sessionSyncPssKb` | {'int': 5294} |
| `supervisorPssKb` | {'int': 5294} |
| `uaGovernorPssKb` | {'int': 5294} |
| `unrecognizedNodeProcesses` | {'int': 5294} |
| `unrecognizedNodePssKb` | {'int': 5294} |
| `webBotAuthPssKb` | {'int': 5294} |
| `windowRouterPssKb` | {'int': 5294} |
| `xfcePanelPssKb` | {'int': 5294} |
| `xvfbPssKb` | {'int': 5294} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1183} |
| `kind` | {'str': 1183} |
| `source` | {'str': 1183} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5294 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
