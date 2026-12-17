# sandbox_telemetry_parse — 2026-12-17 07:08:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4482342 lines=9749
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4370 |
| `process_role_sample` | 4370 |
| `store_fuse_start` | 999 |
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
| `chromeBrowserPssKb` | {'int': 4370} |
| `chromeGpuPssKb` | {'int': 4370} |
| `chromeOtherPssKb` | {'int': 4370} |
| `chromeProcesses` | {'int': 4370} |
| `chromeProfiles` | {'int': 4370} |
| `chromeRendererMaxPssKb` | {'int': 4370} |
| `chromeRendererPssKb` | {'int': 4370} |
| `chromeRenderers` | {'int': 4370} |
| `chromeTabs` | {'int': 4370} |
| `chromeTabsProbedProfiles` | {'int': 4370} |
| `chromeUtilityPssKb` | {'int': 4370} |
| `desktopPssKb` | {'int': 4370} |
| `hostPssKb` | {'int': 4370} |
| `kind` | {'str': 4370} |
| `memAvailableKb` | {'int': 4370} |
| `memTotalKb` | {'int': 4370} |
| `otherPssKb` | {'int': 4370} |
| `processes` | {'int': 4370} |
| `pssFallbackProcesses` | {'int': 4370} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4370} |
| `boundedLogPssKb` | {'int': 4370} |
| `boxNodeOtherPssKb` | {'int': 4370} |
| `cookiePersistPssKb` | {'int': 4370} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4370} |
| `execDaemonWindowProcesses` | {'int': 4370} |
| `execDaemonWindowPssKb` | {'int': 4370} |
| `kind` | {'str': 4370} |
| `playwrightServerPssKb` | {'int': 4370} |
| `playwrightWorkerPssKb` | {'int': 4370} |
| `sandHostPssKb` | {'int': 4370} |
| `sessionSyncPssKb` | {'int': 4370} |
| `supervisorPssKb` | {'int': 4370} |
| `uaGovernorPssKb` | {'int': 4370} |
| `unrecognizedNodeProcesses` | {'int': 4370} |
| `unrecognizedNodePssKb` | {'int': 4370} |
| `webBotAuthPssKb` | {'int': 4370} |
| `windowRouterPssKb` | {'int': 4370} |
| `xfcePanelPssKb` | {'int': 4370} |
| `xvfbPssKb` | {'int': 4370} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 999} |
| `kind` | {'str': 999} |
| `source` | {'str': 999} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4370 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
