# sandbox_telemetry_parse — 2026-12-18 04:29:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5452982 lines=11829
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5317 |
| `process_role_sample` | 5317 |
| `store_fuse_start` | 1185 |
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
| `chromeBrowserPssKb` | {'int': 5317} |
| `chromeGpuPssKb` | {'int': 5317} |
| `chromeOtherPssKb` | {'int': 5317} |
| `chromeProcesses` | {'int': 5317} |
| `chromeProfiles` | {'int': 5317} |
| `chromeRendererMaxPssKb` | {'int': 5317} |
| `chromeRendererPssKb` | {'int': 5317} |
| `chromeRenderers` | {'int': 5317} |
| `chromeTabs` | {'int': 5317} |
| `chromeTabsProbedProfiles` | {'int': 5317} |
| `chromeUtilityPssKb` | {'int': 5317} |
| `desktopPssKb` | {'int': 5317} |
| `hostPssKb` | {'int': 5317} |
| `kind` | {'str': 5317} |
| `memAvailableKb` | {'int': 5317} |
| `memTotalKb` | {'int': 5317} |
| `otherPssKb` | {'int': 5317} |
| `processes` | {'int': 5317} |
| `pssFallbackProcesses` | {'int': 5317} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5317} |
| `boundedLogPssKb` | {'int': 5317} |
| `boxNodeOtherPssKb` | {'int': 5317} |
| `cookiePersistPssKb` | {'int': 5317} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5317} |
| `execDaemonWindowProcesses` | {'int': 5317} |
| `execDaemonWindowPssKb` | {'int': 5317} |
| `kind` | {'str': 5317} |
| `playwrightServerPssKb` | {'int': 5317} |
| `playwrightWorkerPssKb` | {'int': 5317} |
| `sandHostPssKb` | {'int': 5317} |
| `sessionSyncPssKb` | {'int': 5317} |
| `supervisorPssKb` | {'int': 5317} |
| `uaGovernorPssKb` | {'int': 5317} |
| `unrecognizedNodeProcesses` | {'int': 5317} |
| `unrecognizedNodePssKb` | {'int': 5317} |
| `webBotAuthPssKb` | {'int': 5317} |
| `windowRouterPssKb` | {'int': 5317} |
| `xfcePanelPssKb` | {'int': 5317} |
| `xvfbPssKb` | {'int': 5317} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1185} |
| `kind` | {'str': 1185} |
| `source` | {'str': 1185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5317 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
