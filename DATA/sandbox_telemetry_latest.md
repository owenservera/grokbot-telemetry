# sandbox_telemetry_parse — 2026-12-22 02:10:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7132675 lines=15468
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6960 |
| `process_role_sample` | 6960 |
| `store_fuse_start` | 1536 |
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
| `chromeBrowserPssKb` | {'int': 6960} |
| `chromeGpuPssKb` | {'int': 6960} |
| `chromeOtherPssKb` | {'int': 6960} |
| `chromeProcesses` | {'int': 6960} |
| `chromeProfiles` | {'int': 6960} |
| `chromeRendererMaxPssKb` | {'int': 6960} |
| `chromeRendererPssKb` | {'int': 6960} |
| `chromeRenderers` | {'int': 6960} |
| `chromeTabs` | {'int': 6960} |
| `chromeTabsProbedProfiles` | {'int': 6960} |
| `chromeUtilityPssKb` | {'int': 6960} |
| `desktopPssKb` | {'int': 6960} |
| `hostPssKb` | {'int': 6960} |
| `kind` | {'str': 6960} |
| `memAvailableKb` | {'int': 6960} |
| `memTotalKb` | {'int': 6960} |
| `otherPssKb` | {'int': 6960} |
| `processes` | {'int': 6960} |
| `pssFallbackProcesses` | {'int': 6960} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6960} |
| `boundedLogPssKb` | {'int': 6960} |
| `boxNodeOtherPssKb` | {'int': 6960} |
| `cookiePersistPssKb` | {'int': 6960} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6960} |
| `execDaemonWindowProcesses` | {'int': 6960} |
| `execDaemonWindowPssKb` | {'int': 6960} |
| `kind` | {'str': 6960} |
| `playwrightServerPssKb` | {'int': 6960} |
| `playwrightWorkerPssKb` | {'int': 6960} |
| `sandHostPssKb` | {'int': 6960} |
| `sessionSyncPssKb` | {'int': 6960} |
| `supervisorPssKb` | {'int': 6960} |
| `uaGovernorPssKb` | {'int': 6960} |
| `unrecognizedNodeProcesses` | {'int': 6960} |
| `unrecognizedNodePssKb` | {'int': 6960} |
| `webBotAuthPssKb` | {'int': 6960} |
| `windowRouterPssKb` | {'int': 6960} |
| `xfcePanelPssKb` | {'int': 6960} |
| `xvfbPssKb` | {'int': 6960} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1536} |
| `kind` | {'str': 1536} |
| `source` | {'str': 1536} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6960 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
