# sandbox_telemetry_parse — 2026-12-18 10:16:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5702128 lines=12367
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5561 |
| `process_role_sample` | 5561 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5561} |
| `chromeGpuPssKb` | {'int': 5561} |
| `chromeOtherPssKb` | {'int': 5561} |
| `chromeProcesses` | {'int': 5561} |
| `chromeProfiles` | {'int': 5561} |
| `chromeRendererMaxPssKb` | {'int': 5561} |
| `chromeRendererPssKb` | {'int': 5561} |
| `chromeRenderers` | {'int': 5561} |
| `chromeTabs` | {'int': 5561} |
| `chromeTabsProbedProfiles` | {'int': 5561} |
| `chromeUtilityPssKb` | {'int': 5561} |
| `desktopPssKb` | {'int': 5561} |
| `hostPssKb` | {'int': 5561} |
| `kind` | {'str': 5561} |
| `memAvailableKb` | {'int': 5561} |
| `memTotalKb` | {'int': 5561} |
| `otherPssKb` | {'int': 5561} |
| `processes` | {'int': 5561} |
| `pssFallbackProcesses` | {'int': 5561} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5561} |
| `boundedLogPssKb` | {'int': 5561} |
| `boxNodeOtherPssKb` | {'int': 5561} |
| `cookiePersistPssKb` | {'int': 5561} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5561} |
| `execDaemonWindowProcesses` | {'int': 5561} |
| `execDaemonWindowPssKb` | {'int': 5561} |
| `kind` | {'str': 5561} |
| `playwrightServerPssKb` | {'int': 5561} |
| `playwrightWorkerPssKb` | {'int': 5561} |
| `sandHostPssKb` | {'int': 5561} |
| `sessionSyncPssKb` | {'int': 5561} |
| `supervisorPssKb` | {'int': 5561} |
| `uaGovernorPssKb` | {'int': 5561} |
| `unrecognizedNodeProcesses` | {'int': 5561} |
| `unrecognizedNodePssKb` | {'int': 5561} |
| `webBotAuthPssKb` | {'int': 5561} |
| `windowRouterPssKb` | {'int': 5561} |
| `xfcePanelPssKb` | {'int': 5561} |
| `xvfbPssKb` | {'int': 5561} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5561 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
