# sandbox_telemetry_parse — 2026-12-15 00:33:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2074286 lines=4562
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2025 |
| `process_role_sample` | 2025 |
| `store_fuse_start` | 504 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2025} |
| `chromeGpuPssKb` | {'int': 2025} |
| `chromeOtherPssKb` | {'int': 2025} |
| `chromeProcesses` | {'int': 2025} |
| `chromeProfiles` | {'int': 2025} |
| `chromeRendererMaxPssKb` | {'int': 2025} |
| `chromeRendererPssKb` | {'int': 2025} |
| `chromeRenderers` | {'int': 2025} |
| `chromeTabs` | {'int': 2025} |
| `chromeTabsProbedProfiles` | {'int': 2025} |
| `chromeUtilityPssKb` | {'int': 2025} |
| `desktopPssKb` | {'int': 2025} |
| `hostPssKb` | {'int': 2025} |
| `kind` | {'str': 2025} |
| `memAvailableKb` | {'int': 2025} |
| `memTotalKb` | {'int': 2025} |
| `otherPssKb` | {'int': 2025} |
| `processes` | {'int': 2025} |
| `pssFallbackProcesses` | {'int': 2025} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2025} |
| `boundedLogPssKb` | {'int': 2025} |
| `boxNodeOtherPssKb` | {'int': 2025} |
| `cookiePersistPssKb` | {'int': 2025} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2025} |
| `execDaemonWindowProcesses` | {'int': 2025} |
| `execDaemonWindowPssKb` | {'int': 2025} |
| `kind` | {'str': 2025} |
| `playwrightServerPssKb` | {'int': 2025} |
| `playwrightWorkerPssKb` | {'int': 2025} |
| `sandHostPssKb` | {'int': 2025} |
| `sessionSyncPssKb` | {'int': 2025} |
| `supervisorPssKb` | {'int': 2025} |
| `uaGovernorPssKb` | {'int': 2025} |
| `unrecognizedNodeProcesses` | {'int': 2025} |
| `unrecognizedNodePssKb` | {'int': 2025} |
| `webBotAuthPssKb` | {'int': 2025} |
| `windowRouterPssKb` | {'int': 2025} |
| `xfcePanelPssKb` | {'int': 2025} |
| `xvfbPssKb` | {'int': 2025} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 504} |
| `kind` | {'str': 504} |
| `source` | {'str': 504} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2025 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
