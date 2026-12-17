# sandbox_telemetry_parse — 2026-12-17 04:14:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4352756 lines=9468
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4244 |
| `process_role_sample` | 4244 |
| `store_fuse_start` | 970 |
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
| `chromeBrowserPssKb` | {'int': 4244} |
| `chromeGpuPssKb` | {'int': 4244} |
| `chromeOtherPssKb` | {'int': 4244} |
| `chromeProcesses` | {'int': 4244} |
| `chromeProfiles` | {'int': 4244} |
| `chromeRendererMaxPssKb` | {'int': 4244} |
| `chromeRendererPssKb` | {'int': 4244} |
| `chromeRenderers` | {'int': 4244} |
| `chromeTabs` | {'int': 4244} |
| `chromeTabsProbedProfiles` | {'int': 4244} |
| `chromeUtilityPssKb` | {'int': 4244} |
| `desktopPssKb` | {'int': 4244} |
| `hostPssKb` | {'int': 4244} |
| `kind` | {'str': 4244} |
| `memAvailableKb` | {'int': 4244} |
| `memTotalKb` | {'int': 4244} |
| `otherPssKb` | {'int': 4244} |
| `processes` | {'int': 4244} |
| `pssFallbackProcesses` | {'int': 4244} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4244} |
| `boundedLogPssKb` | {'int': 4244} |
| `boxNodeOtherPssKb` | {'int': 4244} |
| `cookiePersistPssKb` | {'int': 4244} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4244} |
| `execDaemonWindowProcesses` | {'int': 4244} |
| `execDaemonWindowPssKb` | {'int': 4244} |
| `kind` | {'str': 4244} |
| `playwrightServerPssKb` | {'int': 4244} |
| `playwrightWorkerPssKb` | {'int': 4244} |
| `sandHostPssKb` | {'int': 4244} |
| `sessionSyncPssKb` | {'int': 4244} |
| `supervisorPssKb` | {'int': 4244} |
| `uaGovernorPssKb` | {'int': 4244} |
| `unrecognizedNodeProcesses` | {'int': 4244} |
| `unrecognizedNodePssKb` | {'int': 4244} |
| `webBotAuthPssKb` | {'int': 4244} |
| `windowRouterPssKb` | {'int': 4244} |
| `xfcePanelPssKb` | {'int': 4244} |
| `xvfbPssKb` | {'int': 4244} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 970} |
| `kind` | {'str': 970} |
| `source` | {'str': 970} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4244 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
