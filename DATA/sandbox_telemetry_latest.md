# sandbox_telemetry_parse — 2026-12-21 16:51:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6729348 lines=14599
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6565 |
| `process_role_sample` | 6565 |
| `store_fuse_start` | 1457 |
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
| `chromeBrowserPssKb` | {'int': 6565} |
| `chromeGpuPssKb` | {'int': 6565} |
| `chromeOtherPssKb` | {'int': 6565} |
| `chromeProcesses` | {'int': 6565} |
| `chromeProfiles` | {'int': 6565} |
| `chromeRendererMaxPssKb` | {'int': 6565} |
| `chromeRendererPssKb` | {'int': 6565} |
| `chromeRenderers` | {'int': 6565} |
| `chromeTabs` | {'int': 6565} |
| `chromeTabsProbedProfiles` | {'int': 6565} |
| `chromeUtilityPssKb` | {'int': 6565} |
| `desktopPssKb` | {'int': 6565} |
| `hostPssKb` | {'int': 6565} |
| `kind` | {'str': 6565} |
| `memAvailableKb` | {'int': 6565} |
| `memTotalKb` | {'int': 6565} |
| `otherPssKb` | {'int': 6565} |
| `processes` | {'int': 6565} |
| `pssFallbackProcesses` | {'int': 6565} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6565} |
| `boundedLogPssKb` | {'int': 6565} |
| `boxNodeOtherPssKb` | {'int': 6565} |
| `cookiePersistPssKb` | {'int': 6565} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6565} |
| `execDaemonWindowProcesses` | {'int': 6565} |
| `execDaemonWindowPssKb` | {'int': 6565} |
| `kind` | {'str': 6565} |
| `playwrightServerPssKb` | {'int': 6565} |
| `playwrightWorkerPssKb` | {'int': 6565} |
| `sandHostPssKb` | {'int': 6565} |
| `sessionSyncPssKb` | {'int': 6565} |
| `supervisorPssKb` | {'int': 6565} |
| `uaGovernorPssKb` | {'int': 6565} |
| `unrecognizedNodeProcesses` | {'int': 6565} |
| `unrecognizedNodePssKb` | {'int': 6565} |
| `webBotAuthPssKb` | {'int': 6565} |
| `windowRouterPssKb` | {'int': 6565} |
| `xfcePanelPssKb` | {'int': 6565} |
| `xvfbPssKb` | {'int': 6565} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1457} |
| `kind` | {'str': 1457} |
| `source` | {'str': 1457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6565 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
