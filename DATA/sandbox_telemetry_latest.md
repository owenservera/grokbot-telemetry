# sandbox_telemetry_parse — 2026-12-21 18:56:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6821132 lines=14794
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6655 |
| `process_role_sample` | 6655 |
| `store_fuse_start` | 1472 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6655} |
| `chromeGpuPssKb` | {'int': 6655} |
| `chromeOtherPssKb` | {'int': 6655} |
| `chromeProcesses` | {'int': 6655} |
| `chromeProfiles` | {'int': 6655} |
| `chromeRendererMaxPssKb` | {'int': 6655} |
| `chromeRendererPssKb` | {'int': 6655} |
| `chromeRenderers` | {'int': 6655} |
| `chromeTabs` | {'int': 6655} |
| `chromeTabsProbedProfiles` | {'int': 6655} |
| `chromeUtilityPssKb` | {'int': 6655} |
| `desktopPssKb` | {'int': 6655} |
| `hostPssKb` | {'int': 6655} |
| `kind` | {'str': 6655} |
| `memAvailableKb` | {'int': 6655} |
| `memTotalKb` | {'int': 6655} |
| `otherPssKb` | {'int': 6655} |
| `processes` | {'int': 6655} |
| `pssFallbackProcesses` | {'int': 6655} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6655} |
| `boundedLogPssKb` | {'int': 6655} |
| `boxNodeOtherPssKb` | {'int': 6655} |
| `cookiePersistPssKb` | {'int': 6655} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6655} |
| `execDaemonWindowProcesses` | {'int': 6655} |
| `execDaemonWindowPssKb` | {'int': 6655} |
| `kind` | {'str': 6655} |
| `playwrightServerPssKb` | {'int': 6655} |
| `playwrightWorkerPssKb` | {'int': 6655} |
| `sandHostPssKb` | {'int': 6655} |
| `sessionSyncPssKb` | {'int': 6655} |
| `supervisorPssKb` | {'int': 6655} |
| `uaGovernorPssKb` | {'int': 6655} |
| `unrecognizedNodeProcesses` | {'int': 6655} |
| `unrecognizedNodePssKb` | {'int': 6655} |
| `webBotAuthPssKb` | {'int': 6655} |
| `windowRouterPssKb` | {'int': 6655} |
| `xfcePanelPssKb` | {'int': 6655} |
| `xvfbPssKb` | {'int': 6655} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1472} |
| `kind` | {'str': 1472} |
| `source` | {'str': 1472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6655 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
