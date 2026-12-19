# sandbox_telemetry_parse — 2026-12-19 02:02:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6360066 lines=13800
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6204 |
| `process_role_sample` | 6204 |
| `store_fuse_start` | 1382 |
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
| `chromeBrowserPssKb` | {'int': 6204} |
| `chromeGpuPssKb` | {'int': 6204} |
| `chromeOtherPssKb` | {'int': 6204} |
| `chromeProcesses` | {'int': 6204} |
| `chromeProfiles` | {'int': 6204} |
| `chromeRendererMaxPssKb` | {'int': 6204} |
| `chromeRendererPssKb` | {'int': 6204} |
| `chromeRenderers` | {'int': 6204} |
| `chromeTabs` | {'int': 6204} |
| `chromeTabsProbedProfiles` | {'int': 6204} |
| `chromeUtilityPssKb` | {'int': 6204} |
| `desktopPssKb` | {'int': 6204} |
| `hostPssKb` | {'int': 6204} |
| `kind` | {'str': 6204} |
| `memAvailableKb` | {'int': 6204} |
| `memTotalKb` | {'int': 6204} |
| `otherPssKb` | {'int': 6204} |
| `processes` | {'int': 6204} |
| `pssFallbackProcesses` | {'int': 6204} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6204} |
| `boundedLogPssKb` | {'int': 6204} |
| `boxNodeOtherPssKb` | {'int': 6204} |
| `cookiePersistPssKb` | {'int': 6204} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6204} |
| `execDaemonWindowProcesses` | {'int': 6204} |
| `execDaemonWindowPssKb` | {'int': 6204} |
| `kind` | {'str': 6204} |
| `playwrightServerPssKb` | {'int': 6204} |
| `playwrightWorkerPssKb` | {'int': 6204} |
| `sandHostPssKb` | {'int': 6204} |
| `sessionSyncPssKb` | {'int': 6204} |
| `supervisorPssKb` | {'int': 6204} |
| `uaGovernorPssKb` | {'int': 6204} |
| `unrecognizedNodeProcesses` | {'int': 6204} |
| `unrecognizedNodePssKb` | {'int': 6204} |
| `webBotAuthPssKb` | {'int': 6204} |
| `windowRouterPssKb` | {'int': 6204} |
| `xfcePanelPssKb` | {'int': 6204} |
| `xvfbPssKb` | {'int': 6204} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1382} |
| `kind` | {'str': 1382} |
| `source` | {'str': 1382} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6204 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
