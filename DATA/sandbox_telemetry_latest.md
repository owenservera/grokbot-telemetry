# sandbox_telemetry_parse — 2026-12-22 13:55:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7616045 lines=16519
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7431 |
| `process_role_sample` | 7431 |
| `store_fuse_start` | 1645 |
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
| `chromeBrowserPssKb` | {'int': 7431} |
| `chromeGpuPssKb` | {'int': 7431} |
| `chromeOtherPssKb` | {'int': 7431} |
| `chromeProcesses` | {'int': 7431} |
| `chromeProfiles` | {'int': 7431} |
| `chromeRendererMaxPssKb` | {'int': 7431} |
| `chromeRendererPssKb` | {'int': 7431} |
| `chromeRenderers` | {'int': 7431} |
| `chromeTabs` | {'int': 7431} |
| `chromeTabsProbedProfiles` | {'int': 7431} |
| `chromeUtilityPssKb` | {'int': 7431} |
| `desktopPssKb` | {'int': 7431} |
| `hostPssKb` | {'int': 7431} |
| `kind` | {'str': 7431} |
| `memAvailableKb` | {'int': 7431} |
| `memTotalKb` | {'int': 7431} |
| `otherPssKb` | {'int': 7431} |
| `processes` | {'int': 7431} |
| `pssFallbackProcesses` | {'int': 7431} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7431} |
| `boundedLogPssKb` | {'int': 7431} |
| `boxNodeOtherPssKb` | {'int': 7431} |
| `cookiePersistPssKb` | {'int': 7431} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7431} |
| `execDaemonWindowProcesses` | {'int': 7431} |
| `execDaemonWindowPssKb` | {'int': 7431} |
| `kind` | {'str': 7431} |
| `playwrightServerPssKb` | {'int': 7431} |
| `playwrightWorkerPssKb` | {'int': 7431} |
| `sandHostPssKb` | {'int': 7431} |
| `sessionSyncPssKb` | {'int': 7431} |
| `supervisorPssKb` | {'int': 7431} |
| `uaGovernorPssKb` | {'int': 7431} |
| `unrecognizedNodeProcesses` | {'int': 7431} |
| `unrecognizedNodePssKb` | {'int': 7431} |
| `webBotAuthPssKb` | {'int': 7431} |
| `windowRouterPssKb` | {'int': 7431} |
| `xfcePanelPssKb` | {'int': 7431} |
| `xvfbPssKb` | {'int': 7431} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1645} |
| `kind` | {'str': 1645} |
| `source` | {'str': 1645} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7431 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
