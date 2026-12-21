# sandbox_telemetry_parse — 2026-12-21 21:42:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6943326 lines=15054
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6775 |
| `process_role_sample` | 6775 |
| `store_fuse_start` | 1492 |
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
| `chromeBrowserPssKb` | {'int': 6775} |
| `chromeGpuPssKb` | {'int': 6775} |
| `chromeOtherPssKb` | {'int': 6775} |
| `chromeProcesses` | {'int': 6775} |
| `chromeProfiles` | {'int': 6775} |
| `chromeRendererMaxPssKb` | {'int': 6775} |
| `chromeRendererPssKb` | {'int': 6775} |
| `chromeRenderers` | {'int': 6775} |
| `chromeTabs` | {'int': 6775} |
| `chromeTabsProbedProfiles` | {'int': 6775} |
| `chromeUtilityPssKb` | {'int': 6775} |
| `desktopPssKb` | {'int': 6775} |
| `hostPssKb` | {'int': 6775} |
| `kind` | {'str': 6775} |
| `memAvailableKb` | {'int': 6775} |
| `memTotalKb` | {'int': 6775} |
| `otherPssKb` | {'int': 6775} |
| `processes` | {'int': 6775} |
| `pssFallbackProcesses` | {'int': 6775} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6775} |
| `boundedLogPssKb` | {'int': 6775} |
| `boxNodeOtherPssKb` | {'int': 6775} |
| `cookiePersistPssKb` | {'int': 6775} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6775} |
| `execDaemonWindowProcesses` | {'int': 6775} |
| `execDaemonWindowPssKb` | {'int': 6775} |
| `kind` | {'str': 6775} |
| `playwrightServerPssKb` | {'int': 6775} |
| `playwrightWorkerPssKb` | {'int': 6775} |
| `sandHostPssKb` | {'int': 6775} |
| `sessionSyncPssKb` | {'int': 6775} |
| `supervisorPssKb` | {'int': 6775} |
| `uaGovernorPssKb` | {'int': 6775} |
| `unrecognizedNodeProcesses` | {'int': 6775} |
| `unrecognizedNodePssKb` | {'int': 6775} |
| `webBotAuthPssKb` | {'int': 6775} |
| `windowRouterPssKb` | {'int': 6775} |
| `xfcePanelPssKb` | {'int': 6775} |
| `xvfbPssKb` | {'int': 6775} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1492} |
| `kind` | {'str': 1492} |
| `source` | {'str': 1492} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6775 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
