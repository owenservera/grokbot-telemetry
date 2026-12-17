# sandbox_telemetry_parse — 2026-12-17 04:09:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4348638 lines=9459
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4240 |
| `process_role_sample` | 4240 |
| `store_fuse_start` | 969 |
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
| `chromeBrowserPssKb` | {'int': 4240} |
| `chromeGpuPssKb` | {'int': 4240} |
| `chromeOtherPssKb` | {'int': 4240} |
| `chromeProcesses` | {'int': 4240} |
| `chromeProfiles` | {'int': 4240} |
| `chromeRendererMaxPssKb` | {'int': 4240} |
| `chromeRendererPssKb` | {'int': 4240} |
| `chromeRenderers` | {'int': 4240} |
| `chromeTabs` | {'int': 4240} |
| `chromeTabsProbedProfiles` | {'int': 4240} |
| `chromeUtilityPssKb` | {'int': 4240} |
| `desktopPssKb` | {'int': 4240} |
| `hostPssKb` | {'int': 4240} |
| `kind` | {'str': 4240} |
| `memAvailableKb` | {'int': 4240} |
| `memTotalKb` | {'int': 4240} |
| `otherPssKb` | {'int': 4240} |
| `processes` | {'int': 4240} |
| `pssFallbackProcesses` | {'int': 4240} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4240} |
| `boundedLogPssKb` | {'int': 4240} |
| `boxNodeOtherPssKb` | {'int': 4240} |
| `cookiePersistPssKb` | {'int': 4240} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4240} |
| `execDaemonWindowProcesses` | {'int': 4240} |
| `execDaemonWindowPssKb` | {'int': 4240} |
| `kind` | {'str': 4240} |
| `playwrightServerPssKb` | {'int': 4240} |
| `playwrightWorkerPssKb` | {'int': 4240} |
| `sandHostPssKb` | {'int': 4240} |
| `sessionSyncPssKb` | {'int': 4240} |
| `supervisorPssKb` | {'int': 4240} |
| `uaGovernorPssKb` | {'int': 4240} |
| `unrecognizedNodeProcesses` | {'int': 4240} |
| `unrecognizedNodePssKb` | {'int': 4240} |
| `webBotAuthPssKb` | {'int': 4240} |
| `windowRouterPssKb` | {'int': 4240} |
| `xfcePanelPssKb` | {'int': 4240} |
| `xvfbPssKb` | {'int': 4240} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 969} |
| `kind` | {'str': 969} |
| `source` | {'str': 969} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4240 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
