# sandbox_telemetry_parse — 2026-12-22 12:52:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7570010 lines=16422
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7386 |
| `process_role_sample` | 7386 |
| `store_fuse_start` | 1638 |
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
| `chromeBrowserPssKb` | {'int': 7386} |
| `chromeGpuPssKb` | {'int': 7386} |
| `chromeOtherPssKb` | {'int': 7386} |
| `chromeProcesses` | {'int': 7386} |
| `chromeProfiles` | {'int': 7386} |
| `chromeRendererMaxPssKb` | {'int': 7386} |
| `chromeRendererPssKb` | {'int': 7386} |
| `chromeRenderers` | {'int': 7386} |
| `chromeTabs` | {'int': 7386} |
| `chromeTabsProbedProfiles` | {'int': 7386} |
| `chromeUtilityPssKb` | {'int': 7386} |
| `desktopPssKb` | {'int': 7386} |
| `hostPssKb` | {'int': 7386} |
| `kind` | {'str': 7386} |
| `memAvailableKb` | {'int': 7386} |
| `memTotalKb` | {'int': 7386} |
| `otherPssKb` | {'int': 7386} |
| `processes` | {'int': 7386} |
| `pssFallbackProcesses` | {'int': 7386} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7386} |
| `boundedLogPssKb` | {'int': 7386} |
| `boxNodeOtherPssKb` | {'int': 7386} |
| `cookiePersistPssKb` | {'int': 7386} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7386} |
| `execDaemonWindowProcesses` | {'int': 7386} |
| `execDaemonWindowPssKb` | {'int': 7386} |
| `kind` | {'str': 7386} |
| `playwrightServerPssKb` | {'int': 7386} |
| `playwrightWorkerPssKb` | {'int': 7386} |
| `sandHostPssKb` | {'int': 7386} |
| `sessionSyncPssKb` | {'int': 7386} |
| `supervisorPssKb` | {'int': 7386} |
| `uaGovernorPssKb` | {'int': 7386} |
| `unrecognizedNodeProcesses` | {'int': 7386} |
| `unrecognizedNodePssKb` | {'int': 7386} |
| `webBotAuthPssKb` | {'int': 7386} |
| `windowRouterPssKb` | {'int': 7386} |
| `xfcePanelPssKb` | {'int': 7386} |
| `xvfbPssKb` | {'int': 7386} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1638} |
| `kind` | {'str': 1638} |
| `source` | {'str': 1638} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7386 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
