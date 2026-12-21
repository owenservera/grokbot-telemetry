# sandbox_telemetry_parse — 2026-12-21 15:06:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6651856 lines=14433
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6489 |
| `process_role_sample` | 6489 |
| `store_fuse_start` | 1443 |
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
| `chromeBrowserPssKb` | {'int': 6489} |
| `chromeGpuPssKb` | {'int': 6489} |
| `chromeOtherPssKb` | {'int': 6489} |
| `chromeProcesses` | {'int': 6489} |
| `chromeProfiles` | {'int': 6489} |
| `chromeRendererMaxPssKb` | {'int': 6489} |
| `chromeRendererPssKb` | {'int': 6489} |
| `chromeRenderers` | {'int': 6489} |
| `chromeTabs` | {'int': 6489} |
| `chromeTabsProbedProfiles` | {'int': 6489} |
| `chromeUtilityPssKb` | {'int': 6489} |
| `desktopPssKb` | {'int': 6489} |
| `hostPssKb` | {'int': 6489} |
| `kind` | {'str': 6489} |
| `memAvailableKb` | {'int': 6489} |
| `memTotalKb` | {'int': 6489} |
| `otherPssKb` | {'int': 6489} |
| `processes` | {'int': 6489} |
| `pssFallbackProcesses` | {'int': 6489} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6489} |
| `boundedLogPssKb` | {'int': 6489} |
| `boxNodeOtherPssKb` | {'int': 6489} |
| `cookiePersistPssKb` | {'int': 6489} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6489} |
| `execDaemonWindowProcesses` | {'int': 6489} |
| `execDaemonWindowPssKb` | {'int': 6489} |
| `kind` | {'str': 6489} |
| `playwrightServerPssKb` | {'int': 6489} |
| `playwrightWorkerPssKb` | {'int': 6489} |
| `sandHostPssKb` | {'int': 6489} |
| `sessionSyncPssKb` | {'int': 6489} |
| `supervisorPssKb` | {'int': 6489} |
| `uaGovernorPssKb` | {'int': 6489} |
| `unrecognizedNodeProcesses` | {'int': 6489} |
| `unrecognizedNodePssKb` | {'int': 6489} |
| `webBotAuthPssKb` | {'int': 6489} |
| `windowRouterPssKb` | {'int': 6489} |
| `xfcePanelPssKb` | {'int': 6489} |
| `xvfbPssKb` | {'int': 6489} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1443} |
| `kind` | {'str': 1443} |
| `source` | {'str': 1443} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6489 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
