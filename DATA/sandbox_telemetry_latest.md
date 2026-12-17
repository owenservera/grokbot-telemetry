# sandbox_telemetry_parse — 2026-12-17 03:23:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4311714 lines=9380
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4204 |
| `process_role_sample` | 4204 |
| `store_fuse_start` | 962 |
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
| `chromeBrowserPssKb` | {'int': 4204} |
| `chromeGpuPssKb` | {'int': 4204} |
| `chromeOtherPssKb` | {'int': 4204} |
| `chromeProcesses` | {'int': 4204} |
| `chromeProfiles` | {'int': 4204} |
| `chromeRendererMaxPssKb` | {'int': 4204} |
| `chromeRendererPssKb` | {'int': 4204} |
| `chromeRenderers` | {'int': 4204} |
| `chromeTabs` | {'int': 4204} |
| `chromeTabsProbedProfiles` | {'int': 4204} |
| `chromeUtilityPssKb` | {'int': 4204} |
| `desktopPssKb` | {'int': 4204} |
| `hostPssKb` | {'int': 4204} |
| `kind` | {'str': 4204} |
| `memAvailableKb` | {'int': 4204} |
| `memTotalKb` | {'int': 4204} |
| `otherPssKb` | {'int': 4204} |
| `processes` | {'int': 4204} |
| `pssFallbackProcesses` | {'int': 4204} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4204} |
| `boundedLogPssKb` | {'int': 4204} |
| `boxNodeOtherPssKb` | {'int': 4204} |
| `cookiePersistPssKb` | {'int': 4204} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4204} |
| `execDaemonWindowProcesses` | {'int': 4204} |
| `execDaemonWindowPssKb` | {'int': 4204} |
| `kind` | {'str': 4204} |
| `playwrightServerPssKb` | {'int': 4204} |
| `playwrightWorkerPssKb` | {'int': 4204} |
| `sandHostPssKb` | {'int': 4204} |
| `sessionSyncPssKb` | {'int': 4204} |
| `supervisorPssKb` | {'int': 4204} |
| `uaGovernorPssKb` | {'int': 4204} |
| `unrecognizedNodeProcesses` | {'int': 4204} |
| `unrecognizedNodePssKb` | {'int': 4204} |
| `webBotAuthPssKb` | {'int': 4204} |
| `windowRouterPssKb` | {'int': 4204} |
| `xfcePanelPssKb` | {'int': 4204} |
| `xvfbPssKb` | {'int': 4204} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 962} |
| `kind` | {'str': 962} |
| `source` | {'str': 962} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4204 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
