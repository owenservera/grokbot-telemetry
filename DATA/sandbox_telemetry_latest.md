# sandbox_telemetry_parse — 2026-12-18 19:58:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6100641 lines=13239
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5950 |
| `process_role_sample` | 5950 |
| `store_fuse_start` | 1329 |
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
| `chromeBrowserPssKb` | {'int': 5950} |
| `chromeGpuPssKb` | {'int': 5950} |
| `chromeOtherPssKb` | {'int': 5950} |
| `chromeProcesses` | {'int': 5950} |
| `chromeProfiles` | {'int': 5950} |
| `chromeRendererMaxPssKb` | {'int': 5950} |
| `chromeRendererPssKb` | {'int': 5950} |
| `chromeRenderers` | {'int': 5950} |
| `chromeTabs` | {'int': 5950} |
| `chromeTabsProbedProfiles` | {'int': 5950} |
| `chromeUtilityPssKb` | {'int': 5950} |
| `desktopPssKb` | {'int': 5950} |
| `hostPssKb` | {'int': 5950} |
| `kind` | {'str': 5950} |
| `memAvailableKb` | {'int': 5950} |
| `memTotalKb` | {'int': 5950} |
| `otherPssKb` | {'int': 5950} |
| `processes` | {'int': 5950} |
| `pssFallbackProcesses` | {'int': 5950} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5950} |
| `boundedLogPssKb` | {'int': 5950} |
| `boxNodeOtherPssKb` | {'int': 5950} |
| `cookiePersistPssKb` | {'int': 5950} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5950} |
| `execDaemonWindowProcesses` | {'int': 5950} |
| `execDaemonWindowPssKb` | {'int': 5950} |
| `kind` | {'str': 5950} |
| `playwrightServerPssKb` | {'int': 5950} |
| `playwrightWorkerPssKb` | {'int': 5950} |
| `sandHostPssKb` | {'int': 5950} |
| `sessionSyncPssKb` | {'int': 5950} |
| `supervisorPssKb` | {'int': 5950} |
| `uaGovernorPssKb` | {'int': 5950} |
| `unrecognizedNodeProcesses` | {'int': 5950} |
| `unrecognizedNodePssKb` | {'int': 5950} |
| `webBotAuthPssKb` | {'int': 5950} |
| `windowRouterPssKb` | {'int': 5950} |
| `xfcePanelPssKb` | {'int': 5950} |
| `xvfbPssKb` | {'int': 5950} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1329} |
| `kind` | {'str': 1329} |
| `source` | {'str': 1329} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5950 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
