# sandbox_telemetry_parse — 2026-12-15 06:28:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2330046 lines=5116
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2274 |
| `process_role_sample` | 2274 |
| `store_fuse_start` | 560 |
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
| `chromeBrowserPssKb` | {'int': 2274} |
| `chromeGpuPssKb` | {'int': 2274} |
| `chromeOtherPssKb` | {'int': 2274} |
| `chromeProcesses` | {'int': 2274} |
| `chromeProfiles` | {'int': 2274} |
| `chromeRendererMaxPssKb` | {'int': 2274} |
| `chromeRendererPssKb` | {'int': 2274} |
| `chromeRenderers` | {'int': 2274} |
| `chromeTabs` | {'int': 2274} |
| `chromeTabsProbedProfiles` | {'int': 2274} |
| `chromeUtilityPssKb` | {'int': 2274} |
| `desktopPssKb` | {'int': 2274} |
| `hostPssKb` | {'int': 2274} |
| `kind` | {'str': 2274} |
| `memAvailableKb` | {'int': 2274} |
| `memTotalKb` | {'int': 2274} |
| `otherPssKb` | {'int': 2274} |
| `processes` | {'int': 2274} |
| `pssFallbackProcesses` | {'int': 2274} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2274} |
| `boundedLogPssKb` | {'int': 2274} |
| `boxNodeOtherPssKb` | {'int': 2274} |
| `cookiePersistPssKb` | {'int': 2274} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2274} |
| `execDaemonWindowProcesses` | {'int': 2274} |
| `execDaemonWindowPssKb` | {'int': 2274} |
| `kind` | {'str': 2274} |
| `playwrightServerPssKb` | {'int': 2274} |
| `playwrightWorkerPssKb` | {'int': 2274} |
| `sandHostPssKb` | {'int': 2274} |
| `sessionSyncPssKb` | {'int': 2274} |
| `supervisorPssKb` | {'int': 2274} |
| `uaGovernorPssKb` | {'int': 2274} |
| `unrecognizedNodeProcesses` | {'int': 2274} |
| `unrecognizedNodePssKb` | {'int': 2274} |
| `webBotAuthPssKb` | {'int': 2274} |
| `windowRouterPssKb` | {'int': 2274} |
| `xfcePanelPssKb` | {'int': 2274} |
| `xvfbPssKb` | {'int': 2274} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 560} |
| `kind` | {'str': 560} |
| `source` | {'str': 560} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2274 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
